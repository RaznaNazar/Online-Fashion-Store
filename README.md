# 👗 Trendify — Online Fashion Store

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Trendify** is a full-stack e-commerce web application designed for fashion and apparel shopping. It provides a complete storefront experience for customers to browse collections, manage shopping carts, and place orders, backed by dedicated administrative modules to manage products, users, and suppliers.

---

## ✨ Features

### 🛍️ Customer Storefront
- **Categorized Product Browsing**: Dedicated catalog views for **Women**, **Men**, **Kids**, and **New Arrivals**.
- **Product Options**: Size selection (S, M, L, XL, XXL) and quantity adjustment.
- **Dynamic Shopping Cart**: Add items, update quantities, calculate line-item totals, and remove items seamlessly.
- **Multi-step Checkout Flow**: Customer shipping address collection, order summary calculation, and payment method details.
- **Customer Account Portal**:
  - User registration and secure login.
  - Profile management (view & edit user profile details, account deletion).
  - Order tracking and order history views.
- **Informational Pages**: About Us, Contact Us form, Customer Feedback, Terms & Conditions, Exchange & Return Policies, and Privacy Policy.

### 🛡️ Administrative Portals
Trendify includes modular administrative dashboards separated by administrative role:
- **Product Management (`admin5.php`)**: Add new products with image upload, edit product details/prices, and delete obsolete inventory.
- **User Management (`admin1.php`)**: View registered user accounts and manage active users.
- **Supplier Management (`admin3.php`)**: Add, edit, review, and delete supplier contract records and vendor details.

---

## 🗂️ Project Structure

In classic PHP web applications, pages and process scripts reside in the document root so Apache routes requests directly (e.g., `localhost/Online-Fashion-Store/home.php`), while assets and shared logic are neatly grouped into subfolders:

```text
Online-Fashion-Store/
│
├── 📄 config.php                     # Global MySQL database connection script
├── 📄 home.php                       # Main landing / storefront page
├── 📄 index.php                      # Shipping & checkout initiation entry point
│
├── 📁 backend/                       # Server-side business logic & handlers
│   ├── db.php                        # Session initialization and database connection
│   ├── paymentMethodProcess.php      # Processes checkout payment details
│   └── shippingProcess.php           # Processes shipping address & order details
│
├── 📁 src/                           # Frontend static assets
│   ├── 📁 css/                       # Modular stylesheets for all pages & layouts
│   ├── 📁 images/                    # UI icons, brand logos, and banners
│   └── 📁 js/                        # Client-side scripts (cart, checkout, forms)
│
├── 📁 uploads/                       # Uploaded product catalog images
│
├── 🗄️ Storefront Pages & Cart:
│   ├── men.php / women.php / kids.php / newArrival.php   # Product category pages
│   ├── cart.php                      # User shopping cart page
│   ├── add_to_cart.php               # Adds selected item to cart table
│   ├── update_cart.php               # Modifies cart item quantity
│   ├── remove_from_cart.php          # Removes an item from cart
│   ├── shipping.php / payment.php    # Checkout steps
│   ├── summary.html                  # Order summary confirmation
│   ├── OrderDetails.html             # Order details view
│   └── OrderHistory.html             # Order history view
│
├── 👤 User Authentication & Profile:
│   ├── login.php / login.html        # Customer login interface
│   ├── register.php / register.html  # Customer account creation
│   ├── validateLogin.php             # Validates customer credentials against DB
│   ├── profile.php / profile.html    # Customer profile dashboard
│   ├── editProfile.php               # Edit customer account details
│   ├── updateProfile.php             # Updates customer record in DB
│   ├── deleteAccount.php             # Deletes customer profile
│   └── logout.php                    # Destroys active user session
│
├── 🛡️ Admin Management:
│   ├── adminLogin.php / .html        # Admin authentication interface
│   ├── validateAdmin.php             # Validates admin credentials & routes to role
│   ├── dashboard.php                 # Central administrative overview
│   ├── admin1.php                    # Admin User Management portal
│   ├── admin3.php                    # Admin Supplier Management portal
│   ├── admin5.php                    # Admin Product Catalog Management portal
│   ├── addProduct1.html / .php       # Product creation form & handler
│   ├── edit.php                      # Product editing interface
│   ├── insert.php / add.php          # Database insertion handlers
│   ├── editSupplier.php              # Supplier record editor
│   ├── delete.php                    # Deletes product records
│   ├── deleteUser.php                # Deletes customer records
│   └── deleteSupplier.php            # Deletes supplier records
│
├── ℹ️ Informational & Support Pages:
│   ├── about_us.php / .html          # About Trendify
│   ├── contact.html                  # Contact information and inquiry form
│   ├── feedback.html                 # Customer feedback submission
│   ├── exchangepolicy.html           # Return and exchange policies
│   ├── privacypolicy.html            # User privacy policy
│   ├── t&c.html                      # Terms & Conditions
│   └── header.php / footer.php       # Reusable layout header & footer partials
│
├── 🗄️ trendify.sql                    # Complete MySQL database export (tables & sample data)
├── 📄 .gitignore                     # Git ignore rules for clean repository tracking
└── 📄 README.md                      # Project documentation and setup guide
```

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally using **XAMPP** (or WAMP / MAMP / LAMP).

### 1. Prerequisites
- [XAMPP](https://www.apachefriends.org/) (with **PHP 8.x** and **MySQL / MariaDB**) installed.
- Git installed on your system.

### 2. Clone the Repository
Clone this repository directly into your web server's root folder:

- **For XAMPP on Windows**: `C:\xampp\htdocs\`
- **For XAMPP on macOS**: `/Applications/XAMPP/xamppfiles/htdocs/`
- **For Linux (LAMP)**: `/var/www/html/`

```bash
cd C:/xampp/htdocs
git clone https://github.com/RaznaNazar/Online-Fashion-Store.git
```

### 3. Import the Database
1. Launch the **XAMPP Control Panel** and start both **Apache** and **MySQL**.
2. Open your browser and navigate to phpMyAdmin:
   ```
   http://localhost/phpmyadmin/
   ```
3. Create a new database named:
   ```sql
   trendify
   ```
4. Click on the newly created `trendify` database, navigate to the **Import** tab.
5. Select the `trendify.sql` file located in the root of this project and click **Go** / **Import**.

### 4. Verify Database Configuration
The database connection settings are located in:
- `config.php`
- `backend/db.php`

By default, they use standard XAMPP local settings:
```php
$servername = "localhost";
$username = "root";
$password = "";
$database = "trendify";
```
If your MySQL root user has a password or runs on a custom port, update these two files accordingly.

### 5. Run the Application
Open your web browser and navigate to:
```
http://localhost/Online-Fashion-Store/home.php
```
*(Or `http://localhost/Online-Fashion-Store/index.php` for checkout testing).*

---

## 🔑 Default Test Credentials

The database dump (`trendify.sql`) includes pre-populated admin and test user accounts:

### 🛡️ Admin Logins (`adminLogin.php`)
| Role / Panel | Username | Password | Access Area |
| :--- | :--- | :--- | :--- |
| **Admin 1** | `admin1` | `admin1` | User Management (`admin1.php`) |
| **Admin 3** | `admin3` | `admin3` | Supplier Management (`admin3.php`) |
| **Admin 5** | `admin5` | `admin5` | Product Management (`admin5.php`) |

### 👤 Registered User Logins (`login.php`)
| Username | Password | Associated Customer |
| :--- | :--- | :--- |
| `shammi12` | `shammi21` | Shamila Kumari |
| `natasha03` | `natash` | Natasha Thathsarani |
| `amila99` | `amila00` | Amila Perera |
| `sarah89` | `sarah1234` | Sarah William |

*You can also register a brand new account anytime via `register.php`.*

---

## 🛠️ Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **PHP 8** | Server-side routing, database queries, and session handling |
| **MySQL / MariaDB** | Relational database management for products, orders, users, and suppliers |
| **HTML5 & CSS3** | Responsive user interface, layouts, forms, and custom styling |
| **JavaScript (Vanilla)** | Client-side validation, interactive UI, and cart updates |
| **Font Awesome** | UI icons |
| **Google Fonts** | Poppins typography |

---

## 👥 Contributors
Developed as an academic e-commerce development project by the Trendify development team.
