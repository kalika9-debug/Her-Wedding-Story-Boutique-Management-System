# Her-Wedding-Story-Boutique-Management-System
# README.md

# Her Wedding Story — Boutique Management System

## Overview
**Her Wedding Story** is a Python desktop application built with **Tkinter** for managing a bridal boutique. It combines a visual dress catalog, a shopping bag/billing system, stock management, sales analytics, and user authentication — all backed by an **Excel workbook** for data storage.

The app is designed for boutique staff and administrators to browse wedding dress collections, create customer invoices with GST, track inventory, and analyze sales performance.

---

## Features

### 1. User Authentication
- Sign up / Sign in with phone or email
- Passwords hashed with PBKDF2-HMAC-SHA256 (100,000 iterations + random salt)
- First registered user automatically becomes **Admin**; subsequent users are **Staff**
- Activity logging for sign-ins, failed logins, and sign-ups

### 2. Boutique Gallery
- Dress photos organized by category and subcategory:
  - **Pre-Wedding**: Haldi, Mehendi, Sangeet
  - **Wedding**: Red Bride, Pastel Bride
  - **Post-Wedding**: Reception
- Responsive grid layout (auto-adjusts column count to window width)
- Category and subcategory filter chips
- Custom dress names (e.g., "Marigold Glow", "Crimson Empress")
- "Add to Bag" button with stock validation

### 3. Billing & Invoicing
- Shopping bag with quantity tracking
- Customer name + 10-digit phone validation
- Payment modes: Cash, Card, UPI
- Automatic **12% GST** calculation
- Generates a text invoice saved to `invoices/invoice_XXXXX.txt`
- Stock automatically decremented on sale

### 4. Stock Management
- View all dresses with ID, name, category, subcategory, price, and stock
- **Admin-only** restock feature (add 1–500 pieces)

### 5. Sales History
- Displays last 300 sales with date, customer, phone, total, and payment mode

### 6. Analytics Dashboard
- Bar chart of revenue by subcategory
- Text report including:
  - Total bills, revenue, average bill
  - Top 5 best-selling dresses
  - Revenue by category
  - Payment mode split
  - Low stock alerts (under 5 pieces)
  - Activity counts by action and user
- **Generate 100 Test Sales** button for demo/testing data

### 7. Activity Log
- Tracks user actions (sign in, add to bag, sales, restocks, failures)
- Displays last 300 entries with timestamp and user

---

## Project Structure

```
Her_Wedding_Story/
├── Main_Her_Wedding_Story_.ipynb     # Main application notebook
├── Her_Wedding_Story_data.xlsx       # Auto-created Excel data store
├── images/
│   ├── Pre-Wedding/
│   │   ├── Haldi/
│   │   ├── Mehendi/
│   │   └── Sangeet/
│   ├── Wedding/
│   │   ├── Red Bride/
│   │   └── Pastel Bride/
│   └── Post-Wedding/
│       └── Reception/
└── invoices/
    └── invoice_00001.txt             # Auto-generated invoices
```

---

## Data Storage (Excel Sheets)

The workbook `Her_Wedding_Story_data.xlsx` contains one sheet per table:

| Sheet | Columns |
|---|---|
| `products` | id, name, category, subcategory, image, price, stock |
| `customers` | id, name, phone |
| `sales` | id, date, customer_id, subtotal, gst, total, payment |
| `sale_items` | id, sale_id, product_id, qty, price |
| `users` | id, full_name, phone, email, pass_hash, salt, role, created |
| `activity_log` | id, ts, user, action, detail |

---

## Requirements

- **Python 3.10+**
- **openpyxl** — Excel read/write
- **Pillow** *(optional)* — needed for JPG/JPEG photos (PNG/GIF work without it)

```bash
pip install openpyxl pillow
```

Tkinter ships with standard Python installations.

---

## How to Run

1. Place dress photos (`.png`, `.gif`, `.jpg`, `.jpeg`) into the appropriate subcategory folders under `images/`.
2. Open `Main_Her_Wedding_Story_.ipynb` in Jupyter Notebook / JupyterLab.
3. Run the main code cell.
4. On first launch:
   - The Excel workbook is created automatically
   - Dress records are generated from the photos found
   - You'll be prompted to sign in — click **"New here? Create an account"** to register the first (Admin) user
5. Start browsing, adding to bag, and billing.

---

## Pricing Logic

Dress prices are auto-assigned per category using a fixed random seed (42) for reproducibility:

| Category | Price Range (Rs.) |
|---|---|
| Pre-Wedding | 8,000 – 25,000 |
| Wedding | 25,000 – 80,000 |
| Post-Wedding | 10,000 – 35,000 |

Initial stock is randomly set between **20 and 40 pieces** per dress.

---

## Notes & Limitations

- Photos are matched to dress names in **sorted filename order** — renaming files changes which dress gets which name.
- Up to **30 photos per subcategory** are loaded (`MAX_PER_SUB = 30`).
- The Excel file must be **closed in Microsoft Excel** while the app is running, or saving will fail with a warning.
- Image paths are stored relative (`Category/Subcategory/file`) so the project folder can be moved between computers.
- Test sales generated via the Analytics tab create real records — use only for demo/practice data.

---

## License
Personal/educational project. Feel free to adapt for your own boutique.
