# Modules

IsekaiPHP includes a comprehensive module system that allows you to extend the framework with reusable, self-contained functionality.

## Overview

Modules are self-contained packages that can:
- Register routes, views, and middleware
- Provide their own migrations
- Publish assets (CSS, JS, images)
- Register services via service providers
- Extend framework capabilities (mail drivers, cache drivers, storage drivers)
- Have dependencies on other modules
- Have independent Composer dependencies

## Module Structure

A module follows this directory structure:

```
modules/your-module/
├── module.json           # Module manifest
├── composer.json         # Module dependencies
├── README.md            # Module documentation
├── src/
│   ├── Module.php       # Module class
│   └── ServiceProvider.php  # Service provider (optional)
├── routes/
│   ├── web.php          # Web routes
│   └── api.php          # API routes
├── views/               # Blade templates
├── migrations/          # Database migrations
├── config/              # Configuration files
└── assets/              # Public assets (CSS, JS, images)
```

## Creating a Module

### Using CLI

The easiest way to create a module:

```bash
php isekai module:make blog-module
```

This creates a complete module structure with all necessary files.

### Manual Creation

1. **Create module directory:**

```bash
mkdir -p modules/blog-module
```

2. **Create module.json manifest:**

```json
{
    "name": "blog-module",
    "display_name": "Blog Module",
    "version": "1.0.0",
    "description": "A blog module for IsekaiPHP",
    "author": "Your Name",
    "license": "MIT",
    "requires": {
        "modules": {}
    },
    "extra": {
        "module": {
            "namespace": "BlogModule",
            "class": "BlogModule\\Module",
            "service_provider": "BlogModule\\ServiceProvider"
        }
    }
}
```

3. **Create Module class:**

```php
<?php

namespace BlogModule;

use IsekaiPHP\Core\Module as BaseModule;
use IsekaiPHP\Core\Container;

class Module extends BaseModule
{
    public function register(Container $container): void
    {
        // Register services here
    }

    public function boot(Container $container): void
    {
        // Boot services here
    }
}
```

## Module Manifest (module.json)

The `module.json` file defines module metadata:

```json
{
    "name": "module-name",
    "display_name": "Display Name",
    "version": "1.0.0",
    "description": "Module description",
    "author": "Author name",
    "license": "MIT",
    "requires": {
        "modules": {
            "required-module": "^1.0.0"
        }
    },
    "extensions": {
        "mail_drivers": {
            "postmark": "ModuleName\\Mail\\PostmarkDriver"
        },
        "cache_drivers": {},
        "storage_drivers": {}
    },
    "middleware": {
        "global": []
    },
    "extra": {
        "module": {
            "namespace": "ModuleNamespace",
            "class": "ModuleNamespace\\Module",
            "service_provider": "ModuleNamespace\\ServiceProvider"
        }
    }
}
```

### Manifest Fields

- **name** - Unique module identifier (required)
- **display_name** - Human-readable name
- **version** - Module version
- **description** - Module description
- **requires.modules** - Module dependencies (module name → version)
- **extensions** - Framework extensions (mail_drivers, cache_drivers, storage_drivers)
- **middleware.global** - Global middleware classes
- **extra.module.namespace** - PHP namespace
- **extra.module.class** - Module class name
- **extra.module.service_provider** - Service provider class name

## Module Class

Every module extends the base `Module` class:

```php
<?php

namespace YourModule;

use IsekaiPHP\Core\Module as BaseModule;
use IsekaiPHP\Core\Container;

class Module extends BaseModule
{
    /**
     * Register the module
     * Called when module is first loaded
     */
    public function register(Container $container): void
    {
        // Bind services
        $container->singleton(YourService::class);
    }

    /**
     * Boot the module
     * Called after all modules are registered
     */
    public function boot(Container $container): void
    {
        // Initialize services that depend on other modules
    }
}
```

## Service Providers

Modules can include service providers for more complex service registration:

```php
<?php

namespace YourModule;

use IsekaiPHP\Core\ServiceProvider;
use IsekaiPHP\Core\Container;

class ServiceProvider implements ServiceProvider
{
    public function register(Container $container): void
    {
        $container->singleton(YourService::class);
    }

    public function boot(Container $container): void
    {
        // Boot logic
    }
}
```

Register it in `module.json`:

```json
{
    "extra": {
        "module": {
            "service_provider": "YourModule\\ServiceProvider"
        }
    }
}
```

## Module Routes

Modules can define routes in `routes/web.php` and `routes/api.php`:

```php
// routes/web.php
/** @var \IsekaiPHP\Http\Router $router */
$router = $GLOBALS['app']->getRouter();

$router->get('/posts', [PostController::class, 'index']);
```

Routes are automatically prefixed with `/modules/{module-name}`.

**Example:**
- Module: `blog-module`
- Route: `/posts`
- Actual URL: `/modules/blog-module/posts`

## Module Views

Module views are registered with a namespace:

```blade
{{-- Use module view in application --}}
@include('blog-module::post.index')

{{-- Or in module routes --}}
return $this->view('blog-module::post.index');
```

Views are stored in the module's `views/` directory.

## Module Migrations

Module migrations are stored in `migrations/` directory and are automatically included when running:

```bash
php isekai migrate
```

Migrations from all enabled modules are run in dependency order.

## Module Assets

Modules can publish assets (CSS, JS, images) to the public directory:

```bash
php isekai module:publish blog-module
```

This copies assets from `modules/blog-module/assets/` to `public/modules/blog-module/`.

Access assets via:

```html
<link rel="stylesheet" href="/modules/blog-module/css/style.css">
<script src="/modules/blog-module/js/app.js"></script>
```

## Module Configuration

Module configuration files in `config/` are automatically loaded:

```php
// modules/blog-module/config/module.php
return [
    'posts_per_page' => 10,
];
```

Access in code:

```php
$config = $app->getModuleManager()->getModuleConfig('blog-module', 'module');
$postsPerPage = $config['posts_per_page'];
```

Or via Config:

```php
$postsPerPage = Config::get('modules.blog-module.module.posts_per_page');
```

## Module Dependencies

Modules can depend on other modules:

```json
{
    "requires": {
        "modules": {
            "auth-module": "^1.0.0",
            "mail-module": "^2.0.0"
        }
    }
}
```

Dependencies are resolved automatically. Modules are loaded in dependency order (topological sort).

**Circular dependencies** are detected and will throw an exception.

## Extending Framework

Modules can extend the framework by registering custom drivers:

### Mail Drivers

```json
{
    "extensions": {
        "mail_drivers": {
            "postmark": "YourModule\\Mail\\PostmarkDriver"
        }
    }
}
```

### Cache Drivers

```json
{
    "extensions": {
        "cache_drivers": {
            "memcached": "YourModule\\Cache\\MemcachedDriver"
        }
    }
}
```

### Storage Drivers

```json
{
    "extensions": {
        "storage_drivers": {
            "azure": "YourModule\\Storage\\AzureDriver"
        }
    }
}
```

## Module Middleware

Register global middleware:

```json
{
    "middleware": {
        "global": [
            "YourModule\\Middleware\\YourMiddleware"
        ]
    }
}
```

## Module Lifecycle

Modules go through this lifecycle:

1. **Discovery** - Modules are discovered in `modules/` directory
2. **Dependency Resolution** - Dependencies are sorted
3. **Composer Install** - Module dependencies are installed
4. **Loading** - Module classes are loaded
5. **Service Provider Registration** - Service providers are registered
6. **Module Registration** - `register()` is called
7. **Module Boot** - `boot()` is called
8. **Extension Registration** - Custom drivers are registered
9. **Route Registration** - Routes are registered
10. **View Registration** - Views are registered
11. **Middleware Registration** - Middleware is registered

## Enabling/Disabling Modules

### Enable a Module

```bash
php isekai module:enable blog-module
```

Or edit `config/modules.php`:

```php
return [
    'disabled' => [], // Remove module from this array
];
```

### Disable a Module

```bash
php isekai module:disable blog-module
```

Or edit `config/modules.php`:

```php
return [
    'disabled' => ['blog-module'],
];
```

Disabled modules are not loaded, but their files remain on disk.

## Module Management Commands

### List Modules

```bash
php isekai module:list
```

Shows all installed modules with status and dependencies.

### Install Module Dependencies

```bash
php isekai module:install blog-module
```

Runs `composer install` in the module directory.

### Install All Module Dependencies

```bash
php isekai module:install-all
```

Installs dependencies for all modules.

### Publish Module Assets

```bash
php isekai module:publish blog-module
php isekai module:publish blog-module --force  # Force republish
```

### Publish All Module Assets

```bash
php isekai module:publish-all
php isekai module:publish-all --force
```

## Module Configuration File

Configure modules in `config/modules.php`:

```php
return [
    'route_prefix' => 'modules',
    'disabled' => [],
    'auto_install_dependencies' => true,
];
```

**Options:**
- **route_prefix** - Prefix for module routes (default: `modules`)
- **disabled** - Array of disabled module names
- **auto_install_dependencies** - Automatically install module dependencies (default: `true`)

## Accessing Modules

Get module manager from application:

```php
$moduleManager = $app->getModuleManager();
$modules = $moduleManager->getModules();
$module = $moduleManager->getModule('blog-module');
```

## Best Practices

### Module Naming

Use kebab-case for module names:
- ✅ `blog-module`
- ✅ `user-management`
- ❌ `BlogModule`
- ❌ `user_management`

### Module Structure

Keep modules focused and self-contained:
- One module = one feature/domain
- Keep dependencies minimal
- Use service providers for complex setup

### Versioning

Follow semantic versioning for modules:
- `1.0.0` - Initial release
- `1.1.0` - New features (backward compatible)
- `2.0.0` - Breaking changes

### Dependencies

Declare all module dependencies:

```json
{
    "requires": {
        "modules": {
            "auth-module": "^1.0.0"
        }
    }
}
```

### Testing Modules

Test modules independently:
- Each module can have its own tests
- Use module's `composer.json` for test dependencies

---

Next: Learn about [Cache](Cache) for caching functionality.

