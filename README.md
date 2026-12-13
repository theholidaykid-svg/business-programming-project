# Customer Support Ticket Management System

A Flask application for customer support requests with separate customer and administrator access. Customer accounts own their tickets and can see their personal ticket history. Administrators manage all tickets and are the only users allowed to change ticket status.

## Requirements

- Python 3.9 or later
- pip

## Install

From the project directory, create and activate a virtual environment if desired, then install the dependency:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Initialise and run

The database and `Account`, `Ticket`, and `TicketStatusHistory` tables are created automatically when the app or Flask CLI first starts. The default database file is `database.db` in the project directory. Existing `Ticket` databases are migrated with a nullable owner field; older tickets remain unassigned and visible to administrators only. Existing status changes cannot be reconstructed, so their status timeline starts recording from the next update. No sample data is inserted.

```powershell
python -m flask --app app create-admin
```

Follow the prompts to create an administrator account. Repeat the command for each admin login you need. Admin creation is terminal-only; there is no admin registration page on the website. Passwords are stored as secure hashes, not plain text. Start the app:

```powershell
python app.py
```

By default, open [http://127.0.0.1:5000](http://127.0.0.1:5000). To use another port if 5000 is already occupied:

```powershell
$env:PORT = "5055"
python app.py
```

Then open [http://127.0.0.1:5055](http://127.0.0.1:5055). Customers can create their own accounts from the registration page. Stop the development server with `Ctrl+C`.

For deployment, set a private, persistent `SECRET_KEY`, serve the app over HTTPS, and use a production WSGI server rather than the built-in development server. Create every admin account through the private Flask CLI command; public registration creates customer accounts only.

## Run tests

The automated tests use Python's built-in `unittest` module and a temporary SQLite database:

```powershell
python -m unittest discover -s tests -v
```

See [tests/TEST_CASES.md](tests/TEST_CASES.md) for the automated test coverage and manual user acceptance checks.

## Features

- Create tickets with required-field, email and customer-name validation (numbers are not allowed in names).
- Register and log in as a customer; passwords are stored using Werkzeug's password hashing.
- See and search only tickets belonging to the signed-in customer account.
- Open a separate admin dashboard to search and manage every ticket.
- Restrict ticket status changes to authenticated administrators; customers can edit their own request details but not its status.
- Show a per-ticket status timeline with the initial Open status and each later status change. Admin names are visible only to admins; customer timelines show timestamps without actor names.
- Track Open, In Progress and Resolved statuses and creation/update timestamps.
- Protect form submissions with CSRF tokens and enforce access rules on the server.
- Responsive HTML/CSS interface with client-side validation and a live description character counter.
