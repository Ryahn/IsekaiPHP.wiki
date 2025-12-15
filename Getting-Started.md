# Getting Started

This guide will help you install IsekaiPHP and create your first application.

## Requirements

Before you begin, ensure you have the following installed:

- **PHP 8.1+** with extensions: `pdo`, `pdo_mysql`, `mbstring`, `openssl`, `json`, `tokenizer`
- **Composer** - PHP dependency manager
- **MySQL 5.7+** (or compatible database like MariaDB)
- **Node.js 18+** and **npm** (for frontend asset bundling)
- **Docker & Docker Compose** (optional, for containerized deployment)

## Installation

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd IsekaiPHP
```

### Step 2: Install PHP Dependencies

```bash
composer install
```

This will install all PHP dependencies including:
- Illuminate components (Database, View, Pagination, Events)
- Symfony components (HTTP Foundation, Console)
- Other required packages

### Step 3: Configure Environment

Copy the `.env.example` file to `.env`:

```bash
cp .env.example .env
```

Edit the `.env` file and configure your settings:

```env
APP_NAME=IsekaiPHP
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost
APP_KEY=

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### Step 4: Generate Application Key

Generate an application key:

```bash
php isekai key:generate
```

This will generate a secure key and add it to your `.env` file automatically.

### Step 5: Install Frontend Dependencies

```bash
npm install
```

This installs Vite, SCSS compiler, and other frontend build tools.

### Step 6: Build Frontend Assets

For development (with hot module replacement):

```bash
npm run dev
```

For production:

```bash
npm run build
```

### Step 7: Set Up Database

Create your database:

```sql
CREATE DATABASE your_database_name;
```

Run migrations:

```bash
php isekai migrate
```

This will create all necessary database tables.

## Project Structure

After installation, your project structure will look like this:

```
├── config/              # Configuration files
│   ├── app.php         # Application configuration
│   └── database.php    # Database configuration
├── database/
│   └── migrations/     # Database migrations
├── public/             # Public web root (document root)
│   └── index.php       # Application entry point
├── resources/
│   ├── js/             # JavaScript source files
│   └── scss/           # SCSS source files
├── routes/
│   ├── web.php         # Web routes
│   └── api.php         # API routes
├── src/                # Framework source code
│   ├── Auth/           # Authentication classes
│   ├── Core/           # Core framework classes
│   ├── Database/       # Database management
│   ├── Http/           # HTTP layer (Controllers, Middleware, etc.)
│   └── Models/         # Eloquent models
├── storage/            # Storage for cache, sessions, uploads
├── views/              # Blade templates
├── isekai              # CLI tool
└── composer.json       # PHP dependencies
```

## Your First Application

### Creating a Route

Open `routes/web.php` and add a route:

```php
use IsekaiPHP\Http\Controllers\HomeController;

$router->get('/', [HomeController::class, 'index']);
```

### Creating a Controller

Use the CLI to create a controller:

```bash
php isekai make:controller HomeController
```

This creates `src/Http/Controllers/HomeController.php`:

```php
<?php

namespace IsekaiPHP\Http\Controllers;

use IsekaiPHP\Http\Controller;
use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class HomeController extends Controller
{
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): Response
    {
        return $this->view('index');
    }
}
```

### Creating a View

Create a view file at `views/index.blade.php`:

```blade
@extends('layouts.app')

@section('content')
    <h1>Welcome to IsekaiPHP!</h1>
    <p>This is your first application.</p>
@endsection
```

### Running the Application

#### Development Server

For development, you can use PHP's built-in server:

```bash
php -S localhost:8000 -t public
```

Visit `http://localhost:8000` in your browser.

#### Docker Setup (Optional)

If you're using Docker, start the services:

```bash
docker-compose up -d
```

The application will be available at the URL configured in `docker-compose.yml`.

## Next Steps

Now that you have IsekaiPHP installed, explore these topics:

- **[Architecture](Architecture)** - Understand how the framework works
- **[Routing](Routing)** - Learn about route definitions and parameters
- **[Controllers](Controllers)** - Master controller usage
- **[Database](Database)** - Work with migrations and Eloquent models
- **[Views](Views)** - Create beautiful templates with Blade
- **[Authentication](Authentication)** - Implement user authentication
- **[CLI Commands](CLI-Commands)** - Discover all available CLI commands

## Troubleshooting

### Permission Errors

Make sure the `storage/` directory is writable:

```bash
chmod -R 775 storage
```

### Database Connection Issues

Verify your database credentials in `.env` and ensure:
- Database server is running
- Database exists
- User has proper permissions

### Asset Build Errors

If you encounter issues with frontend assets:
- Ensure Node.js 18+ is installed
- Run `npm install` again
- Check that ports 5173 (Vite dev server) are available

### Migration Errors

If migrations fail:
- Check database connection settings
- Ensure database exists
- Verify user has CREATE TABLE permissions

---

Ready to build something amazing? Check out the [Examples](Examples) page for common use cases!

