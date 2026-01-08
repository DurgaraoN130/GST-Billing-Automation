# GST-Billing-Automation
A lightweight, web-based GST Billing Automation System designed to help small and medium enterprises (SMEs) in India generate GST-compliant invoices, manage inventory, and automate tax calculations efficiently.

📌 Project Overview

With the introduction of GST in India, businesses are required to generate standardized invoices and file regular tax reports. Manual billing or spreadsheet-based systems are error-prone and inefficient.

This project automates:

GST invoice generation

CGST, SGST, and IGST calculations

Inventory management

GSTR report preparation

The system is built using Python (Flask), HTML/CSS, and SQLite, making it lightweight, cost-effective, and easy to deploy.

🚀 Features

✅ GST-compliant invoice generation

✅ Automatic CGST, SGST & IGST calculation

✅ Client & vendor management

✅ Product & inventory tracking

✅ PDF invoice and report generation

✅ GSTR-1 and GSTR-3B report support

✅ Role-based login (Admin / Staff)

✅ Dashboard with sales & tax summaries

🛠️ Technology Stack
Backend

Python 3.8+

Flask Framework

SQLite Database

ReportLab (PDF generation)

Flask-Login (Authentication)

Frontend

HTML5

CSS3

Bootstrap (optional)

JavaScript

Chart.js (Dashboard analytics)

🧩 System Modules

User Management

Admin & Staff login

Role-based access control

Client & Vendor Management

Store GSTIN, address, and contact details

Product Management

HSN codes

GST rates

Stock quantity tracking

Invoice Generation

Auto invoice number

Real-time tax calculation

PDF export

Inventory Management

Automatic stock updates after billing

Low-stock alerts

Reports Module

GSTR-1 & GSTR-3B reports

Sales & tax summaries

PDF export

Dashboard

Total sales

Tax collected

Invoice count

🗄️ Database Design (Key Tables)

users

customers

products

invoices

invoice_items

suppliers (optional)

purchases (optional)

All tables are normalized up to 3rd Normal Form (3NF).

⚙️ Installation & Setup
# Clone the repository
git clone https://github.com/your-username/gst-billing-automation.git

# Navigate to project directory
cd gst-billing-automation

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py


Open your browser and visit:

http://127.0.0.1:5000

🧪 Testing

Module-wise testing performed

Invoice generation and GST calculations validated

Exception handling for invalid inputs

PDF generation tested for accuracy

📈 Future Enhancements

GST API-based return filing

E-Way bill integration

QR code on invoices

Mobile-responsive UI

Cloud database support (MySQL/PostgreSQL)

🎯 Conclusion

The GST Billing Automation System provides an efficient, accurate, and cost-effective solution for GST billing and compliance. By automating critical billing operations, it reduces manual effort, minimizes errors, and helps SMEs remain GST-compliant.
