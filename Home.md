# IsekaiPHP Framework

Welcome to the IsekaiPHP wiki! IsekaiPHP is a lightweight, Laravel-inspired micro framework for PHP. Built as a minimal base framework that can be extended for your specific needs.

## Overview

IsekaiPHP provides a clean, simple foundation for building PHP applications with:

- **Module system** - Comprehensive modular architecture for extending functionality
- **Simple authentication system** - User login/logout with session management
- **CSRF protection** - Built-in CSRF middleware for form security
- **Blade templating** - Laravel's powerful Blade templating engine
- **Eloquent ORM** - Laravel's elegant ORM for database interactions
- **CLI tool** - Laravel-inspired Artisan CLI with make commands
- **Vite integration** - Modern frontend asset bundling with SCSS support
- **Controller-based architecture** - Clean separation of concerns
- **Middleware support** - Flexible middleware system
- **Route groups and prefixes** - Organized route definitions
- **Cache system** - Multiple cache drivers (file, array, redis)
- **Event system** - Publish/subscribe event dispatcher
- **Mail system** - Multiple mail drivers (SMTP, Mailgun, SendGrid)
- **Session management** - Multiple session drivers (file, database, cookie)
- **Storage abstraction** - File storage with local and S3 drivers
- **Logging system** - PSR-3 compatible logging with multiple channels
- **Validation system** - FormRequest and Validator classes
- **API Resources** - Transform data for API responses

## Quick Navigation

### Getting Started
- **[Getting Started](Getting-Started)** - Installation, setup, and your first application

### Core Concepts
- **[Architecture](Architecture)** - Framework structure, dependency injection, and core concepts
- **[Modules](Modules)** - Module system, creating modules, and module management
- **[Routing](Routing)** - Route definitions, parameters, groups, and middleware
- **[Controllers](Controllers)** - Controller usage and best practices
- **[Middleware](Middleware)** - Creating and using middleware (CSRF, Auth)
- **[Validation](Validation)** - FormRequest validation and Validator usage

### Data & Views
- **[Database](Database)** - Database configuration, migrations, and Eloquent ORM
- **[Views](Views)** - Blade templating, layouts, and rendering
- **[Authentication](Authentication)** - User authentication, login/logout, sessions

### Framework Services
- **[Cache](Cache)** - Cache system with multiple drivers
- **[Events](Events)** - Event dispatcher and event-driven programming
- **[Mail](Mail)** - Mail system with multiple drivers
- **[Session](Session)** - Session management with multiple drivers
- **[Storage](Storage)** - File storage abstraction with local and S3 drivers
- **[Logging](Logging)** - PSR-3 compatible logging system

### Tools & Configuration
- **[CLI Commands](CLI-Commands)** - IsekaiPHP CLI tool commands (migrate, make:*, module:*, etc.)
- **[Frontend Assets](Frontend-Assets)** - Vite asset management and SCSS compilation
- **[Configuration](Configuration)** - Config files, environment variables, and settings

### Reference & Guides
- **[API Reference](API-Reference)** - Complete API reference for all classes and methods
- **[Examples](Examples)** - Practical code examples and common use cases
- **[Deployment](Deployment)** - Docker setup, production deployment, and best practices

## Features at a Glance

### Simple & Lightweight
IsekaiPHP is designed to be minimal and easy to understand. No unnecessary complexity—just the essentials you need to build web applications.

### Laravel-Inspired
If you're familiar with Laravel, you'll feel right at home. The framework borrows concepts and patterns from Laravel while maintaining simplicity.

### Modern Tooling
- **Vite** for fast frontend development and optimized production builds
- **SCSS** support for modern CSS development
- **Composer** for dependency management
- **Docker** support for containerized development

### Developer-Friendly
- CLI tool for common tasks (`php isekai migrate`, `php isekai make:controller`, etc.)
- Clear project structure
- Well-documented codebase
- PSR-12 code standards

## Requirements

- PHP 8.1+
- MySQL 5.7+ (or compatible database)
- Composer
- Node.js 18+ and npm (for frontend asset bundling)
- Docker & Docker Compose (optional, for containerized deployment)

## Getting Help

For issues, questions, or contributions, please refer to the main project repository. Each documentation page includes code examples and practical usage patterns to help you get started quickly.

---

**Ready to start?** Head over to [Getting Started](Getting-Started) to install and set up your first IsekaiPHP application!
