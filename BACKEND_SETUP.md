# 🚀 Backend Setup Guide

This guide will help you enable the full backend functionality for your ICT930 e-commerce project.

## 📋 Prerequisites

- **XAMPP** (Apache + MySQL + PHP)
- **Web Browser**
- **Text Editor** (VS Code, Sublime, etc.)

## 🗄️ Database Setup

### Step 1: Start XAMPP Services
1. Open **XAMPP Control Panel**
2. Start **Apache** and **MySQL** services
3. Ensure both services are running (green status)

### Step 2: Create Database
1. Open your web browser
2. Go to `http://localhost/phpmyadmin`
3. Click **"New"** to create a new database
4. Name it: `ict930_ecommerce`
5. Click **"Create"**

### Step 3: Import Database Schema
1. Select your `ict930_ecommerce` database
2. Click the **"Import"** tab
3. Click **"Choose File"**
4. Navigate to your project folder: `ict930-ecommerce/database/ecommerce.sql`
5. Click **"Go"** to import

✅ **Success!** You should see tables created with sample data.

## ⚙️ PHP Configuration

### Step 1: Update Database Credentials
Open `ict930-ecommerce/php/config.php` and update these lines if needed:

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'ict930_ecommerce');
define('DB_USER', 'root');      // Your MySQL username
define('DB_PASS', '');          // Your MySQL password (usually empty in XAMPP)
```

### Step 2: Enable Backend Mode
Open `ict930-ecommerce/js/main.js` and change:

```javascript
const CONFIG = {
    USE_BACKEND: true,  // Change from false to true
    API_BASE_URL: 'php/',
    STORAGE_TYPE: 'localStorage'
};
```

## 🌐 Testing the Setup

### Step 1: Access Your Site
1. Place your `ict930-ecommerce` folder in `xampp/htdocs/`
2. Open browser and go to: `http://localhost/ict930-ecommerce/`

### Step 2: Test Backend Features

#### Test User Registration:
1. Go to `http://localhost/ict930-ecommerce/register.html`
2. Fill out the registration form
3. Submit - you should be redirected to dashboard

#### Test Product Loading:
1. Go to `http://localhost/ict930-ecommerce/products.html`
2. Products should load from database
3. Try filtering by category

#### Test Admin Features:
1. Go to `http://localhost/ict930-ecommerce/admin.html`
2. Login with: `admin@techstore.com` / `admin123`
3. Try adding/editing products

## 📊 Database Tables Created

| Table | Purpose |
|-------|---------|
| `users` | User accounts and profiles |
| `categories` | Product categories |
| `products` | Product catalog |
| `orders` | Customer orders |
| `order_items` | Individual order items |
| `cart_items` | Persistent shopping cart |
| `user_addresses` | Saved addresses |
| `admin_users` | Admin permissions |

## 🔐 Default Admin Account

- **Email**: `admin@techstore.com`
- **Password**: `admin123`
- **Role**: Admin (full access)

⚠️ **Important**: Change this password in production!

## 🛠️ API Endpoints

Your backend provides these API endpoints:

### Authentication
- `POST php/auth.php?action=register` - User registration
- `POST php/auth.php?action=login` - User login
- `POST php/auth.php?action=logout` - User logout
- `GET php/auth.php?action=profile` - Get user profile
- `PUT php/auth.php?action=profile` - Update profile

### Products
- `GET php/products.php` - Get products (with filtering)
- `POST php/products.php` - Create product (admin)
- `PUT php/products.php?id=1` - Update product (admin)
- `DELETE php/products.php?id=1` - Delete product (admin)

### Orders
- `POST php/orders.php` - Create order
- `GET php/orders.php?action=user` - Get user orders
- `GET php/orders.php?action=admin` - Get all orders (admin)
- `PUT php/orders.php?id=ORD-123` - Update order status (admin)

## 🔍 Troubleshooting

### Common Issues:

#### "Database connection failed"
- Check XAMPP MySQL is running
- Verify database credentials in `config.php`
- Ensure database `ict930_ecommerce` exists

#### "Internal server error"
- Check PHP error logs in XAMPP
- Ensure all PHP files are in correct location
- Verify file permissions

#### "Products not loading"
- Check browser console for errors
- Verify `USE_BACKEND: true` in `main.js`
- Test API directly: `http://localhost/ict930-ecommerce/php/products.php`

#### "Admin login not working"
- Ensure database was imported correctly
- Check if admin user exists in `users` table
- Verify password: `admin123`

## 📈 Features Enabled with Backend

✅ **User Management**
- Real user registration/login
- Profile management
- Password security

✅ **Product Management**
- Database-driven product catalog
- Admin CRUD operations
- Stock management

✅ **Order Processing**
- Persistent order storage
- Order history
- Admin order management

✅ **Shopping Cart**
- Persistent cart across sessions
- Stock validation
- Real-time inventory

✅ **Admin Dashboard**
- User management
- Product management
- Order tracking
- Sales analytics

## 🚀 Going Live (Optional)

To deploy to a live server:

1. **Upload Files**: Upload all files to your web hosting
2. **Create Database**: Create MySQL database on hosting
3. **Import Schema**: Import `ecommerce.sql`
4. **Update Config**: Update `config.php` with live database credentials
5. **Security**: Change default passwords and API keys

## 📞 Support

If you encounter issues:

1. Check XAMPP error logs
2. Use browser developer tools (F12)
3. Test API endpoints directly
4. Verify database connection

Your e-commerce site now has full backend functionality! 🎉