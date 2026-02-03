# 📧 Python Email Sender (SMTP Automation Tool)

A simple Python-based email automation script that sends emails using Gmail’s SMTP server.

This project demonstrates how to send emails programmatically using Python’s built-in `smtplib` and `email` libraries.

---

## 🚀 Features

* Sends plain text emails
* Uses Gmail SMTP server
* Secure connection via TLS
* Simple function-based implementation
* Easy to extend for attachments or HTML emails

---

## 🛠 Tech Stack

* Python 3.x
* `smtplib` (built-in)
* `email.mime` (built-in)

No external dependencies required.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/python-email-sender.git
cd python-email-sender
```

No additional packages are required.

---

## ▶️ Usage

### 1️⃣ Enable Gmail App Password

To use Gmail securely:

1. Enable **2-Step Verification** on your Google account.
2. Generate an **App Password** from:

   ```
   Google Account → Security → App Passwords
   ```
3. Use the generated app password in the script.

---

### 2️⃣ Configure Credentials

Update the script:

```python
from_email = "your_email@gmail.com"
password = "your_app_password"
```

⚠️ **Never commit real credentials to a public repository.**

---

### 3️⃣ Send Email

Uncomment and modify:

```python
send_email("client@example.com", "Test Subject", "Hello from Python!")
```

Run:

```bash
python email_sender.py
```

---

## ⚙️ How It Works

1. Creates a multipart email message.
2. Connects to Gmail’s SMTP server (`smtp.gmail.com`, port 587).
3. Starts TLS encryption.
4. Authenticates using email and app password.
5. Sends the email.
6. Closes the connection.

---

## 🔒 Security Best Practices

❌ Do NOT hardcode credentials in production.
✅ Use environment variables instead:

Example:

```python
import os

from_email = os.getenv("EMAIL_ADDRESS")
password = os.getenv("EMAIL_PASSWORD")
```

Then set environment variables:

**Windows:**

```bash
set EMAIL_ADDRESS=your_email@gmail.com
set EMAIL_PASSWORD=your_app_password
```

**Mac/Linux:**

```bash
export EMAIL_ADDRESS=your_email@gmail.com
export EMAIL_PASSWORD=your_app_password
```

---

## 📌 Use Cases

* Automated notifications
* Contact form backend
* Alert systems
* Report delivery automation
* DevOps monitoring alerts

---

## 🔧 Possible Enhancements

* HTML email support
* File attachments
* Bulk email sending
* Rate limiting
* Logging system
* CLI argument support
* OAuth2 authentication
* Email templates

---

## ⚠️ Important Notes

* Gmail may block login attempts if security settings are not configured correctly.
* Use app passwords instead of your main account password.
* Respect email sending limits to avoid account suspension.

---

## 📄 License

MIT License — Free to use and modify.

