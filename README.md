
# 🛡️ IRONCLAD GEAR & SUPPLY
The No.1 Tactical Gear Stop Shop in Nairobi, Kenya.**

Ironclad Gear is a professional, production-ready e-commerce platform built with **Django 6.0**. It features a "clean-tactical" aesthetic designed for high performance and ease of use.

---

## 🚀 Key Features
* **Professional UI:** Modern, responsive "glass" header and mobile-first navigation.
* **Tactical Management:** Custom Manager Dashboard for inventory and price control.
* **Cloud Storage:** Fully integrated with **Cloudinary** for persistent, optimized image hosting.
* **Secure Authentication:** Custom login/register flows with built-in **SMTP Gmail Password Reset**.
* **Production Hardened:** Environment variables (.env) for security and **WhiteNoise** for static file serving.
* **WhatsApp Integration:** Direct "Buy" flow that connects customers straight to the shop's support line.

---

## 🛠️ Tech Stack
* **Backend:** Django 6.0 (Python)
* **Frontend:** Tailwind CSS, Inter Fonts
* **Database:** SQLite (Dev) / PostgreSQL (Prod)
* **Media Hosting:** Cloudinary
* **Static Serving:** WhiteNoise

---

## ⚙️ Quick Setup

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/yourusername/ironclad-gear.git](https://github.com/yourusername/ironclad-gear.git)
   cd ironclad-gear
Install dependencies:

Bash

pip install -r requirements.txt
Configure Environment: Create a .env file and add your credentials:

Plaintext

SECRET_KEY=your_key
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
CLOUDINARY_NAME=...
EMAIL_USER=...
Run Migrations & Launch:

Bash

python manage.py migrate
python manage.py runserver
👨‍💻 Developed By
Maintained by ORLANTECH INNOVATIONS


### Pro-Tip: The `requirements.txt`
To make that README "Setup" instructions work, you need to create a `requirements.txt` file so people can install everything at once. Run this in your terminal:

```bash
pip freeze > requirements.txt
