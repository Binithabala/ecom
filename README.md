# 🛒 E-Commerce Web Application

A full-stack E-commerce web application built using Django. This project provides essential features like product listing, user authentication, cart management, and order handling.

---

## 🚀 Features

* 👤 User Registration & Login (Authentication)
* 🛍️ Product Listing & Categories
* 🛒 Add to Cart / Remove from Cart
* 📦 Order Placement (Cash on Delivery)
* 🔍 Search Functionality (optional)
* 🧑‍💼 Admin Panel for Product Management
* 📱 Responsive Design (if frontend styled)

---

## 🛠️ Tech Stack

**Backend:**

* Python
* Django

**Frontend:**

* HTML
* CSS
* JavaScript (optional)
* Bootstrap (if used)

**Database:**

* SQLite (default)

---

## 📂 Project Structure

```
ecommerce_project/
│── ecommerce_project/   # Main Django settings
│── manage.py
│── requirements.txt
│── README.md
│── .gitignore
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/Binithabala/ecom.git
cd ecom
```

### 2️⃣ Create virtual environment

```
python -m venv myvenv
```

### 3️⃣ Activate environment

* Windows:

```
myvenv\Scripts\activate
```

### 4️⃣ Install dependencies

```
pip install -r requirements.txt
```

### 5️⃣ Run migrations

```
python manage.py migrate
```

### 6️⃣ Run server

```
python manage.py runserver
```

👉 Open in browser:

```
http://127.0.0.1:8000/
```

---

## 🔑 Admin Access

Create superuser:

```
python manage.py createsuperuser
```

Access admin panel:

```
http://127.0.0.1:8000/admin/
```

---

## 📸 Screenshots (Add Later)

* Home Page
* Product Page
* Cart Page
* Admin Dashboard

---

## 📦 Future Enhancements

* 💳 Online Payment Integration (Razorpay / Stripe)
* 🔐 JWT Authentication
* 📱 React Frontend Integration
* 📊 Order Tracking System
* ⭐ Product Reviews & Ratings

---

## 🤝 Contributing

Feel free to fork this repository and contribute.

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 🙋‍♀️ Author

**Binitha Bala**

* GitHub: https://github.com/Binithabala

---
