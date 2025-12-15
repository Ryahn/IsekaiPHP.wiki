# Architecture

IsekaiPHP follows a clean, layered architecture that separates concerns and promotes maintainability. This document explains the framework's structure, core components, and how they work together.

## Framework Overview

IsekaiPHP is built on a foundation of core components that handle different aspects of web application development:

```
Request → Router → Middleware → Controller → Response
           ↓
        Container (Dependency Injection)
           ↓
    Models, Services, etc.
```

## Core Components

### Application Class

The `Application` class (`src/Core/Application.php`) is the heart of the framework. It orchestrates the entire request lifecycle.

```12:40:src/Core/Application.php
class Application
{
    protected Container $container;
    protected string $basePath;
    protected Router $router;

    public function __construct(string $basePath)
    {
        $this->basePath = rtrim($basePath, '/');
        $this->container = new Container();

        // Set global app instance early so routes can access it
        $GLOBALS['app'] = $this;

        // Bind core services
        $this->container->singleton(Container::class, function () {
            return $this->container;
        });
        $this->container->singleton(Application::class, function () {
            return $this;
        });
        $this->container->singleton(Router::class, function () {
            return new Router($this->container);
        });

        // Load configuration
        Config::load($this->basePath);

        // Initialize services
        $this->initializeServices();
    }
```

**Key Responsibilities:**
- Manages the service container
- Loads configuration files
- Initializes core services (database, views, router)
- Registers route files
- Handles incoming HTTP requests

### Service Container

The `Container` class (`src/Core/Container.php`) provides dependency injection capabilities. It allows you to:

- **Bind** classes to resolvers
- **Singleton** bindings for shared instances
- **Automatic resolution** of dependencies via reflection

```14:32:src/Core/Container.php
    public function bind(string $abstract, $concrete = null, bool $singleton = false): void
    {
        if ($concrete === null) {
            $concrete = $abstract;
        }

        $this->bindings[$abstract] = [
            'concrete' => $concrete,
            'singleton' => $singleton,
        ];
    }

    /**
     * Bind a singleton instance
     */
    public function singleton(string $abstract, $concrete = null): void
    {
        $this->bind($abstract, $concrete, true);
    }
```

**Usage Example:**
```php
// Bind an interface to an implementation
$container->bind(UserRepositoryInterface::class, UserRepository::class);

// Bind as singleton
$container->singleton(CacheManager::class);

// Resolve from container
$userRepo = $container->make(UserRepositoryInterface::class);
```

### Request Lifecycle

Here's how a request flows through the framework:

1. **Entry Point** (`public/index.php`)
   - Creates Application instance
   - Calls `$app->run()`

2. **Application** (`src/Core/Application.php`)
   - Creates Request from globals
   - Passes to Router for dispatch

3. **Router** (`src/Http/Router.php`)
   - Matches route to request URI
   - Applies middleware
   - Executes route action (controller or closure)

4. **Middleware** (`src/Http/Middleware/`)
   - Processes request before controller
   - Can modify request or response
   - Can short-circuit request

5. **Controller** (`src/Http/Controllers/`)
   - Handles business logic
   - Returns Response

6. **Response** (`src/Http/Response.php`)
   - Sent to client

### Configuration System

Configuration files in `config/` are loaded automatically:

```21:33:src/Core/Config.php
        // Load .env file
        if (file_exists($basePath . '/.env')) {
            $dotenv = \Dotenv\Dotenv::createImmutable($basePath);
            $dotenv->load();
        }

        // Load config files
        $configPath = $basePath . '/config';
        if (is_dir($configPath)) {
            $files = glob($configPath . '/*.php');
            foreach ($files as $file) {
                $key = basename($file, '.php');
                self::$config[$key] = require $file;
```

Access configuration:

```php
// Get config value
$debug = Config::get('app.debug');

// Get nested value
$dbHost = Config::get('database.connections.mysql.host');
```

### Database Management

The `DatabaseManager` (`src/Database/DatabaseManager.php`) initializes Eloquent ORM:

```php
DatabaseManager::initialize($dbConfig);
```

This sets up:
- Database connection via Eloquent Capsule
- Query builder
- Model support

### View System

Blade templating is initialized in `Application::initializeServices()`:

```53:56:src/Core/Application.php
        // Initialize Blade templating
        $viewPath = $this->basePath . '/views';
        $cachePath = $this->basePath . '/storage/cache';
        \IsekaiPHP\Core\View::initialize($viewPath, $cachePath);
```

The `View` class (`src/Core/View.php`) wraps Laravel's Blade engine and provides:
- View rendering
- Global view data sharing
- Custom Blade directives

## Request/Response Flow

### Request Object

The `Request` class (`src/Http/Request.php`) extends Symfony's `Request` and provides:

- Input data access (`input()`, `all()`)
- File uploads (`file()`, `hasFile()`)
- HTTP method detection
- JSON request detection

### Response Object

The `Response` class (`src/Http/Response.php`) extends Symfony's `Response` and provides:

- Content setting
- Header manipulation
- Redirect responses
- JSON responses

## Middleware Pipeline

Middleware wraps requests in a pipeline:

```
Request → Middleware 1 → Middleware 2 → Controller → Response
```

Each middleware receives:
- The `Request` object
- A `$next` closure (the next middleware or controller)

Middleware can:
- Modify the request
- Return early (short-circuit)
- Process the response after controller execution

See [Middleware](Middleware) for detailed information.

## Helper Functions

The framework provides several global helper functions (`src/Core/helpers.php`):

- `base_path($path = '')` - Get base application path
- `auth()` - Get authenticated user
- `csrf_token()` - Get CSRF token
- `csrf_field()` - Generate CSRF hidden input
- `now($tz = null)` - Get current Carbon datetime
- `vite_asset($path)` - Get Vite asset URL
- `vite($entry)` - Generate Vite asset tags

## Global App Instance

The Application instance is stored in `$GLOBALS['app']` for easy access:

```php
$router = $GLOBALS['app']->getRouter();
$container = $GLOBALS['app']->getContainer();
```

This is primarily used in route files (`routes/web.php`, `routes/api.php`).

## Design Patterns

IsekaiPHP uses several design patterns:

- **Dependency Injection** - Via Container
- **Service Locator** - Via global `$GLOBALS['app']`
- **Front Controller** - Single entry point (`public/index.php`)
- **MVC** - Model-View-Controller separation
- **Middleware Pipeline** - Request/response processing

## Extending the Framework

### Custom Service Providers

You can extend the framework by binding services in the container. Create a service provider class:

```php
class MyServiceProvider
{
    public function register(Container $container)
    {
        $container->singleton(MyService::class);
    }
}
```

Register it in `Application::__construct()` or your route files.

### Custom Middleware

Create middleware classes that implement the `handle()` method. See [Middleware](Middleware) for details.

### Custom Blade Directives

Add custom directives in `View::initialize()`:

```php
$compiler->directive('myDirective', function ($expression) {
    return "<?php echo doSomething({$expression}); ?>";
});
```

## Best Practices

1. **Use Controllers** - Keep route files clean, use controllers for logic
2. **Leverage Container** - Inject dependencies rather than creating them
3. **Follow PSR-12** - Maintain consistent code style
4. **Use Configuration** - Store settings in config files, not code
5. **Separate Concerns** - Models for data, Controllers for logic, Views for presentation

---

Next: Learn about [Routing](Routing) to understand how requests are handled.

