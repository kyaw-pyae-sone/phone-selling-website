# 📱 Phone Selling Website

A full-featured E-commerce platform built with **Django** for buying and selling mobile phones. This project includes user authentication, product management, a shopping cart, and order processing.

## 🚀 Features

- **Product Catalog:** Browse phones by brand and model with high-quality images.
- **User Accounts:** Custom user registration, login, and profile management system.
- **Shopping Cart:** Real-time functionality to add, remove, and update phone quantities.
- **Order Management:** Secure checkout process and order history tracking.
- **Admin Dashboard:** Powerful interface to manage products, inventory, and user orders.

## 🛠 Tech Stack

- **Backend:** Django (Python 3.x)
- **Frontend:** HTML5, CSS3 (Bootstrap), JavaScript
- **Database:** SQLite (Development) / PostgreSQL (Production ready)

## 📦 Installation & Setup

1. **Clone the repository:**

   git clone https://github.com/YOUR_USERNAME/phone-selling-web-main.git

   cd phone-selling-web-main

2. **Create a Virtual Environment:**

   python -m venv venv

3. **Activate the Environment:**

   - **Windows:** `venv\Scripts\activate`
   - **Mac/Linux:** `source venv/bin/activate`

4. **Install Dependencies:**

   pip install -r requirements.txt

5. **Apply Database Migrations:**

   python manage.py migrate

6. **Create an Admin Account:**

   python manage.py createsuperuser

7. **Launch the Application:**

   python manage.py runserver

   Access the site at: [http://127.0.0.1:8000/](https://www.google.com/search?q=http://127.0.0.1:8000/)

## 📂 Project Structure

- **/phones** - Catalog, product details, and inventory logic.
- **/cart** - Shopping cart session management.
- **/orders** - Checkout workflow and order records.
- **/user** - Authentication and custom user profiles.
- **/dashboard** - Staff-side management views.
- **/static** - Global CSS, JavaScript, and branding assets.
- **/templates** - Global HTML layout files.

------

*Developed as a modern Django E-commerce solution.*
