# Medical Shop Management System

A multi-shop web application, built with Django, for running a medical store: record medicine purchases from suppliers, sell medicines with bills, track stock and expiry dates, and see profit over time.

Each shop owner registers their own account, and every record is tagged with that account's token, so many shops can use the same installation.

## Features

- **Accounts and login**
  - Shop owners register at `/Account` (user ID, password, shop name, address, contact details).
  - Every new account gets a **7-day trial**. At login the subscription dates are checked, and expired accounts see "Your Subscription Has Expired".
- **Dashboard (`/ShopHome`)**
  - Counts of medicines already expired and expiring within 3, 3-6 and 6-8 months.
  - Count of medicines that are out of stock (to re-order), and total profit.
  - Subscription end date.
- **Purchase entry (`/Purchase_Medicine`)**
  - Supplier invoice details: company, address, phone, GSTIN, PAN, D.L. No., invoice no., date, PO no., salesman.
  - Totals: gross, CGST/SGST (taxable and tax amount), discounts, less/add, net.
  - Multiple medicine lines per invoice: HSN, name, MFG, unit, qty, scheme, batch, expiry, MRP, rate, discount, GST, amount.
  - Saved lines become sellable stock and are also kept as a permanent purchase record.
- **Purchase history (`/Purchase_Medicine_History`)**: all supplier invoices with their medicine lines.
- **Selling (`/Sell_Medicine`)**
  - Choose medicines from stock, enter doctor and patient names and the quantity, and a bill is generated.
  - Stock is reduced automatically.
- **Sell history (`/Sell_Medicine_History`)**: past bills, newest first.
- **Stock views**
  - `/All_Medicine`: all in-stock medicines.
  - `/Expiry_Medicine`: expired medicines plus 3, 6 and 8 month expiry buckets.
  - `/Order_Medicine`: medicines whose quantity has reached 0, with a delete action.
- **Profit (`/Profit`)**: sales total minus purchase total for the last 1, 3 or 6 months (`?period=1m|3m|6m`), shown with Chart.js.
- **Django admin** at `/shopData/` for direct data management.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5.1 (project generated with 5.1.1) |
| Database | SQLite (`db.sqlite3`) |
| Frontend | Django templates, HTML/CSS/JavaScript, Bootstrap 5.3, Font Awesome 6, Chart.js (all via CDN) |
| Extra library | `python-dateutil` (month arithmetic for expiry ranges) |

## Project structure

```
Medical_Shop/
├── manage.py
├── db.sqlite3
├── Medical_Shop/            # project settings, root urls
├── Shop_Management/         # the app
│   ├── models.py            # User, Purchase_Company, Purchase_Medicine_data,
│   │                        # Purchase_Medicine_bill_details, sell_medicine_bills,
│   │                        # sell_medicine_details
│   ├── views.py             # all page logic
│   ├── urls.py              # routes
│   └── migrations/
├── template/                # Login, CreateAccount, Shop/* pages
└── static/                  # CSS and sell.js
```

### Data model

| Model | Purpose |
|---|---|
| `User` | Shop owner account: login, shop details, subscription start/end |
| `Purchase_Company` | One supplier invoice (header and tax totals) |
| `Purchase_Medicine_data` | **Live stock**: one row per purchased medicine line (quantity goes down as it is sold) |
| `Purchase_Medicine_bill_details` | Permanent copy of purchased lines, used for purchase history |
| `sell_medicine_bills` | One sales bill (doctor, patient, date, amount) |
| `sell_medicine_details` | Line items of a sales bill |

## Getting started

```bash
# 1. (optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. install dependencies
pip install django python-dateutil

# 3. run the server (the included db.sqlite3 already has the schema)
python manage.py runserver
```

Open <http://127.0.0.1:8000/>, register through `/Account`, then log in.

To start with an empty database, delete `db.sqlite3`, then run `python manage.py migrate` and `python manage.py createsuperuser`.

## Typical workflow

1. Register an account and log in.
2. Enter a supplier bill in **Purchase Medicine**. Stock is created.
3. Sell from **Sell Medicine**. A bill is saved and stock is reduced.
4. Check **Expiry Medicine** regularly, and **Order Medicine** for items to re-order.
5. See **Profit** for 1, 3 or 6 months.

## Known limitations and suggested improvements

These come from reading the code. They matter mainly if you plan to host this for real users.

- **Security**
  - Passwords are stored and compared as plain text. Use Django's `make_password` / `check_password`, or the built-in auth system.
  - Login details for the project are saved in `System Information/Admin.text`. Remove that file from the repository and change those credentials.
  - `SECRET_KEY` is hard-coded, `DEBUG = True` and `ALLOWED_HOSTS` is empty. Move these to environment variables for production.
- **Data isolation**: the `Profit` view reads purchases and sales for *all* shops, not only the logged-in one. It should filter by the user token like the other views.
- **Missing auth checks**: `deletemedicine/<id>` deletes without checking the session or ownership.
- **Data types**: expiry dates, prices and amounts are stored as text (`CharField`). Date comparisons for expiry and the profit totals depend on consistent `YYYY-MM-DD` formatting. `DateField` and `DecimalField` would be safer.
- **Bill numbering**: new bill and invoice numbers use the global row count, which can clash across shops. A per-shop counter or the primary key would be better.
- **Unfinished pages**: `No_Sell` and `Order_History` are empty placeholders, and `Purchase_Medicine_Company.html` has no URL route.
- **Profit** figure: the dashboard uses (MRP - purchase rate) x quantity sold, while the `/Profit` page uses total sales minus total purchases. The two can differ.
