# Doctor Portal PHP

A PHP-based doctor appointment portal with user authentication and appointment booking functionality.

## Project Structure

```
doctor-portal-php/
├── css/                # Stylesheets
├── img/                # Image assets
├── js/                 # JavaScript files
├── appointment.php     # Appointment booking page
├── connect.php         # Database connection configuration
├── index.php           # Home/landing page
├── login.php           # User login page
└── signup.php          # User registration page
```

## Tech Stack

- **Backend:** PHP
- **Database:** MySQL (configured in `connect.php`)
- **Frontend:** HTML, CSS, JavaScript

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Shaim2373/doctor-portal-php.git
   cd doctor-portal-php
   ```

2. Set up a local PHP environment (e.g., XAMPP, WAMP, or MAMP).

3. Copy the project to your web server's document root.

4. Create a MySQL database and import the required schema (TODO: inspect source files for database schema).

5. Update database credentials in `connect.php`.

6. Access the application via your local web server (e.g., `http://localhost/doctor-portal-php/`).

## Configuration Notes

- **`connect.php`** contains database connection settings — update with your local credentials.
- Do not commit real database credentials to version control.
- Inspect `appointment.php`, `login.php`, and `signup.php` for additional configuration requirements.

## Limitations / Next Steps

- No test suite is configured.
- No dependency management (e.g., Composer) — inspect PHP files for required extensions.
- Plain PHP without a framework — procedural or minimal OOP approach.
- Database schema is not documented in-repo — mark as TODO.
- Security review of input handling and session management is recommended.
- Inspect source files for complete feature documentation.
