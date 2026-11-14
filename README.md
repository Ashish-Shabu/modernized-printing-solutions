# Modernized Printing Solutions

Modernized Printing Solutions is a Flask-based printing service web application. Customers can create accounts, upload documents, configure print orders, make payments, and track order status. Administrators can manage customers, process the order queue, update payment status, and mark orders as completed.

## Features

- Customer registration and login with Firebase Authentication
- Customer dashboard with profile, order, notification, and payment views
- Print-order submission with:
  - Multiple file uploads
  - Print type, copies, paper size, style, binding, and notes
  - PDF page-count detection
  - Online payment through Razorpay
- MongoDB persistence for users, orders, feedback, and notifications
- Admin dashboard for:
  - Viewing customers and all orders
  - Managing customer priority
  - Processing the next queued order
  - Confirming payments
  - Completing orders
- Windows PrintService event monitoring for print-job start and completion events

## Technology stack

- **Backend:** Python, Flask, Flask-CORS
- **Database:** MongoDB via PyMongo
- **Authentication:** Firebase Authentication and Firebase Admin SDK
- **Payments:** Razorpay
- **Frontend:** HTML, CSS, and vanilla JavaScript
- **Document processing:** PyPDF2
- **Print monitoring:** Windows Event Log APIs through `pywin32`

## Project structure

| File | Purpose |
| --- | --- |
| `main.py` | Flask application, API routes, authentication, orders, payments, and page serving |
| `c.py` | Standalone Windows print-event reader |
| `index.html` | Landing page |
| `login.html`, `signup.html` | Authentication pages |
| `dashboard.html` | Customer dashboard navigation |
| `overview.html`, `orders.html`, `notifications.html`, `profile.html` | Customer features |
| `admin.html` | Admin order and customer management |
| `script.js` | Shared frontend script |
| `requirements.txt` | Python dependencies |

## Prerequisites

- Python 3.10 or newer
- MongoDB database
- Firebase project with Authentication enabled
- Razorpay account and API keys
- Windows is required for Windows PrintService event monitoring in `main.py` and `c.py`

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Ashish-Shabu/modernized-printing-solutions.git
   cd modernized-printing-solutions
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

   Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure the external services described below.

5. Start the Flask application:

   ```bash
   python main.py
   ```

6. Open [http://localhost:5000](http://localhost:5000) in a browser.

## Configuration

The backend reads these MongoDB settings from environment variables:

| Variable | Description |
| --- | --- |
| `DB_USER` | MongoDB username |
| `DB_PASSWORD` | MongoDB password |
| `DB_NAME` | MongoDB database name; defaults to `bibs` |
| `DB_CLUSTER` | MongoDB cluster host |

Example:

```bash
export DB_USER="your-user"
export DB_PASSWORD="your-password"
export DB_NAME="bibs"
export DB_CLUSTER="your-cluster.mongodb.net"
```

Firebase and Razorpay configuration must also be supplied securely for the environment. Do not commit Firebase service-account credentials, API keys, Razorpay secrets, database credentials, or Flask secret keys to source control. Rotate any credentials that may previously have been exposed in repository history.

## Important implementation notes

- `main.py` currently starts Flask in debug mode on port `5000`; disable debug mode before production deployment.
- File uploads are sent to the external upload service configured by `upload_file()` in `main.py`.
- Print-event collection depends on the Windows `Microsoft-Windows-PrintService/Operational` log and event IDs `307` and `308`.
- The current admin login flow contains a development-only hardcoded admin path. Replace it with secure, environment-based credentials or a proper role-based authentication flow before deployment.
- Use HTTPS, validate uploaded files and URLs, configure CORS narrowly, and add authentication/authorization checks to administrative endpoints before exposing the service publicly.

## API areas

The Flask backend includes routes for:

- Authentication: `/api/signup`, `/api/login`, `/api/logout`, `/api/forgot-password`
- Orders: `/submit_order`, `/get_orders`, `/get_all_orders`, `/get_order_queue`, `/process_next_order`, `/complete_order`
- Payments: `/create_order`, `/confirm_payment`, `/get_payment_overview`
- Profiles: `/get_user`, `/update_user`, `/update_pfp`, `/update_password`
- Notifications and feedback: `/submit_feedback`
- Print monitoring: `/fetch_print_events`
- PDF utilities: `/get_pdf_page_count`

## License

No license is currently specified. Add a `LICENSE` file before distributing or reusing this project.
