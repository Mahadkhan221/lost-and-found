# 🔍 Lost & Found System

A web-based **Lost and Found platform** built with PHP and MySQL that allows users to report lost items with photos and details, and notify others who find matching items — connecting losers and finders through a smart alert system.

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Database Schema](#database-schema)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Gamification System](#gamification-system)
- [Security Notes](#security-notes)
- [Team](#team)

---

## 📖 About the Project

The **Lost & Found System** is a community-driven web application that helps people recover their lost belongings. Users can:
- Register and log in securely
- Report lost items with a photo, description, category, and location
- Report found items and link them to existing lost reports
- Receive real-time alerts when a match is found nearby
- Confirm a successful item return and earn reward points

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🔐 **User Authentication** | Secure registration & login with hashed passwords |
| 📦 **Report Lost Item** | Upload photo, add description, category, location & date |
| 🎯 **Report Found Item** | Link a found item to an open lost report or report independently |
| 📍 **Smart Location Matching** | Auto-detects if a found item's location matches a lost item |
| 🔔 **Alert System** | Automatic notifications sent to all users when a lost item is reported |
| ✅ **Claim & Confirm Flow** | Owner confirms recovery; finder earns points |
| 🏆 **Gamification** | Points and level system rewards active community members |
| 🌙 **Dark Mode** | Toggle between light and dark themes |
| 🔎 **Search & Filter** | Search items by name or filter by category |
| 📱 **Responsive Design** | Bootstrap-based layout works on all devices |

---

## 🛠️ Tech Stack

- **Backend:** PHP 7.4+
- **Database:** MySQL / MariaDB
- **Frontend:** HTML5, CSS3, Bootstrap 5.3, jQuery 3.6
- **Icons:** Bootstrap Icons
- **Animations:** Animate.css
- **Server:** Apache (XAMPP / WAMP recommended)

---

## 🗄️ Database Schema

The application uses the `lost_and_founds` database with the following tables:

### `users`
| Column | Type | Description |
|--------|------|-------------|
| user_id | INT PK | Auto-incremented user ID |
| username | VARCHAR(50) | Unique username |
| email | VARCHAR(100) | Unique email address |
| password | VARCHAR(255) | Bcrypt hashed password |
| phone | VARCHAR(20) | Contact number |
| points | INT | Reward points (default 0) |
| level | VARCHAR(50) | Beginner / Intermediate / Expert |

### `lost_items`
| Column | Type | Description |
|--------|------|-------------|
| lost_item_id | INT PK | Auto-incremented item ID |
| user_id | INT FK | Owner who reported the item |
| item_name | VARCHAR(100) | Name of the lost item |
| description | TEXT | Detailed description |
| location_id | INT FK | Where it was lost |
| category_id | INT FK | Category of the item |
| date_lost | DATE | Date the item was lost |
| image_path | VARCHAR(255) | Path to uploaded image |
| status | ENUM | `open` / `claimed` / `closed` |

### `found_items`
| Column | Type | Description |
|--------|------|-------------|
| found_item_id | INT PK | Auto-incremented ID |
| user_id | INT FK | Finder who reported |
| lost_item_id | INT FK | Linked lost item (optional) |
| item_name | VARCHAR(100) | Name of found item |
| description | TEXT | Description |
| location_id | INT FK | Where it was found |
| category_id | INT FK | Category |
| date_found | DATE | Date it was found |
| image_path | VARCHAR(255) | Image of found item |
| contact_number | VARCHAR(20) | Finder's contact number |
| status | ENUM | `pending` / `confirmed` / `rejected` |

### `alerts`
| Column | Type | Description |
|--------|------|-------------|
| alert_id | INT PK | Auto-incremented ID |
| user_id | INT FK | Alert recipient |
| lost_item_id | INT FK | Related lost item |
| message | TEXT | Alert message content |
| date_sent | DATETIME | When alert was sent |

### `locations`
| Column | Type | Description |
|--------|------|-------------|
| location_id | INT PK | Auto-incremented ID |
| location_name | VARCHAR(100) | Name of location |

### `categories`
| Column | Type | Description |
|--------|------|-------------|
| category_id | INT PK | Auto-incremented ID |
| category_name | VARCHAR(100) | Category label |

---

## 📁 Project Structure

```
lost-and-found/
│
├── index.php            # Home dashboard — search & browse recent lost items
├── login.php            # User login page
├── register.php         # New user registration
├── logout.php           # Session destroy & redirect
│
├── lost.php             # Report a lost item + view your reported items
├── found.php            # Report a found item + view your found items
├── alerts.php           # View all alerts/notifications
│
├── db.php               # Database connection (creates DB if not exists)
├── connection.php       # Alternative bare connection (used internally)
├── check_location.php   # AJAX endpoint — checks if location matches a lost item
│
├── setup.php            # Initial category/location seed data setup
├── create.php           # Utility: creates tables if missing
├── update_schema.php    # Schema migration utility
│
├── database.sql         # Full SQL dump for manual import
├── style.css            # Custom styles (extends Bootstrap)
│
└── uploads/             # User-uploaded item images (gitignored)
    └── logo.png         # App logo
```

---

## 🚀 Getting Started

### Prerequisites
- **XAMPP** or **WAMP** installed (PHP 7.4+ and MySQL)
- A modern web browser

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Mahadkhan221/lost-and-found.git
   ```

2. **Move to your server root:**
   - Copy the project folder to `C:/xampp/htdocs/lost-and-found/` (XAMPP)
   - Or `C:/wamp64/www/lost-and-found/` (WAMP)

3. **Start Apache & MySQL** from XAMPP/WAMP Control Panel.

4. **Set up the database:**

   **Option A — Auto setup (recommended):**
   Open your browser and visit:
   ```
   http://localhost/lost-and-found/db.php
   ```
   This will auto-create the `lost_and_founds` database. Then visit:
   ```
   http://localhost/lost-and-found/setup.php
   ```
   This seeds default categories and locations.

   **Option B — Manual import:**
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a database named `lost_and_founds`
   - Import the `database.sql` file

5. **Configure your DB credentials** in `db.php`:
   ```php
   $host     = "localhost";
   $username = "root";      // your MySQL username
   $password = "";          // your MySQL password
   $dbname   = "lost_and_founds";
   ```

6. **Open the app:**
   ```
   http://localhost/lost-and-found/login.php
   ```

---

## 📖 How to Use

### 1. Register & Login
- Go to `register.php` → Create an account with username, email, phone, and password
- Login at `login.php`

### 2. Report a Lost Item (`lost.php`)
- Fill in item name, description, location, category, date lost
- Optionally upload a photo
- Submit — all other users will receive an alert automatically

### 3. Report a Found Item (`found.php`)
- Fill in what you found and where
- Optionally link it to an existing open lost report
- If your location matches a lost item, you must provide a contact number
- The lost item owner will receive an alert with your contact info

### 4. Confirm Recovery (`lost.php`)
- If your item shows status **"Claimed"**, you'll see the finder's info
- Click **"Confirm Found"** to close the case
- The finder earns **+10 points**

### 5. View Alerts (`alerts.php`)
- See all notifications relevant to your account

---

## 🏆 Gamification System

Users earn points by helping the community:

| Action | Points |
|--------|--------|
| Item recovery confirmed by owner | +10 points |

**Level Thresholds:**

| Level | Points Required |
|-------|----------------|
| 🟢 Beginner | 0 – 50 points |
| 🟡 Intermediate | 51 – 100 points |
| 🔴 Expert | 101+ points |

---

## 🔒 Security Notes

- Passwords are hashed using PHP's `password_hash()` (bcrypt)
- All DB queries use **prepared statements** to prevent SQL injection
- Input is sanitized with `htmlspecialchars()` before output
- File uploads validate MIME type and extension (jpg, jpeg, png, gif only)
- Session-based authentication protects all pages

> ⚠️ **Important:** Never commit your real database credentials to GitHub.  
> Use environment variables or a `.env` file for production deployments.  
> The `uploads/` folder is excluded from version control to protect user privacy.

---

## 👥 Team

| Name | Role |
|------|------|
| **Musab** | Backend Development |
| **Fasih** | Frontend & UI/UX |
| **Mahad** | Database Design & Integration |

---

## 📄 License

This project is for academic/educational purposes.

---

> *"Lost something? Found something? Let the community help!"* 🤝
