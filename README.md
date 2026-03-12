# Laravel Auth Starter

A clean and lightweight authentication starter kit built with **Laravel Breeze**.  
This repository provides a simple and secure authentication system that can be used as a starting point for Laravel web applications.

It includes login, registration, password reset, and email verification features, making it ideal for quickly bootstrapping new projects.

---

## Features

- User authentication (Login / Register)
- Password reset functionality
- Email verification
- Secure session management
- Clean and minimal UI
- Built with Tailwind CSS
- Easy to extend for real-world applications

---

## Tech Stack

- **Laravel**
- **PHP**
- **Blade**
- **Tailwind CSS**
- **MySQL / PostgreSQL**
- **Laravel Breeze**

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/salmanu360/laravel-auth-starter.git
cd laravel-auth-starter
```

---

### 2. Install dependencies

```bash
composer install
npm install
```

---

### 3. Create environment file

```bash
cp .env.example .env
```

---

### 4. Generate application key

```bash
php artisan key:generate
```

---

### 5. Configure database

Update `.env` with your database configuration:

```
DB_DATABASE=laravel_auth
DB_USERNAME=root
DB_PASSWORD=
```

---

### 6. Run migrations

```bash
php artisan migrate
```

---

### 7. Run development server

```bash
php artisan serve
npm run dev
```

Application will be available at:

```
http://localhost:8000
```

---

## Project Structure

```
app/
bootstrap/
config/
database/
resources/
routes/
storage/
tests/
```

Laravel follows a **clean MVC architecture**, making it easy to extend and maintain.

---

## Purpose of This Repository

This project serves as:

- A **starter template for Laravel authentication projects**
- A **foundation for building full-stack Laravel applications**
- A **portfolio project demonstrating Laravel authentication implementation**

---

## Future Improvements

Possible extensions for this starter project:

- Role-based access control
- API authentication with Laravel Sanctum
- User profile management
- Two-factor authentication
- Admin dashboard

---

## Author

**Muhammad Suliman**

Senior Full-Stack Engineer  

📧 Email: salman.u360@gmail.com  
📞 Phone: +46 790 791 052  
📍 Sundsvall, Sweden  

GitHub:  
https://github.com/salmanu360

---

## Credits

This project is based on the official Laravel Breeze starter kit.

Laravel Breeze:  
https://github.com/laravel/breeze

---

## License

This project follows the same license as Laravel Breeze.
