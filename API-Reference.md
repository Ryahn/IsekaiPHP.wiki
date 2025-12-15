# API Reference

Complete reference for all classes and methods in IsekaiPHP.

## Core Classes

### Application

**Namespace:** `IsekaiPHP\Core\Application`

**Methods:**

- `__construct(string $basePath)` - Initialize application
- `handle(?Request $request = null): Response` - Handle HTTP request
- `run(): void` - Run application (creates request and sends response)
- `getBasePath(): string` - Get base application path
- `getContainer(): Container` - Get service container
- `getRouter(): Router` - Get router instance

### Container

**Namespace:** `IsekaiPHP\Core\Container`

**Methods:**

- `bind(string $abstract, $concrete = null, bool $singleton = false): void` - Bind class to resolver
- `singleton(string $abstract, $concrete = null): void` - Bind as singleton
- `instance(string $abstract, $instance): void` - Register existing instance
- `make(string $abstract, array $parameters = []): mixed` - Resolve from container
- `bound(string $abstract): bool` - Check if binding exists

### Config

**Namespace:** `IsekaiPHP\Core\Config`

**Static Methods:**

- `load(string $basePath): void` - Load configuration files
- `get(string $key, $default = null): mixed` - Get configuration value

**Usage:**

```php
Config::get('app.name');
Config::get('database.connections.mysql.host');
```

### View

**Namespace:** `IsekaiPHP\Core\View`

**Static Methods:**

- `initialize(string $viewPath, string $cachePath): void` - Initialize Blade templating
- `render(string $view, array $data = []): string` - Render view
- `factory(): Factory` - Get view factory
- `share(string $key, $value): void` - Share data with all views

**Usage:**

```php
$html = View::render('index', ['users' => $users]);
```

### DatabaseManager

**Namespace:** `IsekaiPHP\Database\DatabaseManager`

**Static Methods:**

- `initialize(array $config): void` - Initialize Eloquent
- `getCapsule(): ?Capsule` - Get Eloquent Capsule instance
- `connection(?string $name = null)` - Get database connection

## HTTP Classes

### Request

**Namespace:** `IsekaiPHP\Http\Request`

Extends `Symfony\Component\HttpFoundation\Request`

**Methods:**

- `input(string $key, $default = null): mixed` - Get input value
- `all(): array` - Get all input
- `has(string $key): bool` - Check if input exists
- `file(string $key)` - Get uploaded file
- `hasFile(string $key): bool` - Check if file uploaded
- `getMethod(): string` - Get HTTP method
- `getPathInfo(): string` - Get request path
- `expectsJson(): bool` - Check if request expects JSON
- `attributes` - Symfony ParameterBag (route parameters)

**Usage:**

```php
$name = $request->input('name');
$id = $request->attributes->get('id');
```

### Response

**Namespace:** `IsekaiPHP\Http\Response`

Extends `Symfony\Component\HttpFoundation\Response`

**Methods:**

- `__construct($content = '', int $status = 200, array $headers = [])` - Create response
- `static json(array $data, int $status = 200): Response` - Create JSON response
- `static redirect(string $url, int $status = 302): Response` - Create redirect response
- `send(): void` - Send response to client
- `headers` - Symfony ResponseHeaderBag (set headers)

**Usage:**

```php
$response = new Response('Hello');
$response = Response::json(['data' => 'value']);
$response = Response::redirect('/home');
```

### Router

**Namespace:** `IsekaiPHP\Http\Router`

**Methods:**

- `get(string $uri, $action, array $middleware = []): Route` - Register GET route
- `post(string $uri, $action, array $middleware = []): Route` - Register POST route
- `put(string $uri, $action, array $middleware = []): Route` - Register PUT route
- `delete(string $uri, $action, array $middleware = []): Route` - Register DELETE route
- `match(array $methods, string $uri, $action, array $middleware = []): Route` - Register route for multiple methods
- `group(array $attributes, \Closure $callback): void` - Create route group
- `dispatch(Request $request): Response` - Dispatch request to matching route

**Usage:**

```php
$router->get('/users', [UserController::class, 'index']);
$router->group(['prefix' => '/api'], function($router) {
    // Routes here
});
```

### Route

**Namespace:** `IsekaiPHP\Http\Route`

**Methods:**

- `matches(string $uri, ?array &$params = null): bool` - Check if route matches URI
- `getUri(): string` - Get route URI
- `getAction()` - Get route action
- `getMethods(): array` - Get HTTP methods
- `getMiddleware(): array` - Get middleware
- `middleware($middleware): self` - Add middleware

### Controller

**Namespace:** `IsekaiPHP\Http\Controller`

**Abstract class** - Base controller with helper methods

**Methods:**

- `view(string $view, array $data = []): Response` - Return view response
- `json(array $data, int $status = 200): Response` - Return JSON response
- `redirect(string $url, int $status = 302): Response` - Return redirect response
- `validate(Request $request, array $rules): array` - Validate request data

**Usage:**

```php
class UserController extends Controller
{
    public function index(Request $request): Response
    {
        return $this->view('users.index');
    }
}
```

## Authentication

### Authentication

**Namespace:** `IsekaiPHP\Auth\Authentication`

**Methods:**

- `attempt(string $username, string $password, bool $remember = false): bool` - Attempt login
- `login(User $user, bool $remember = false): void` - Login user
- `logout(): void` - Logout user
- `check(): bool` - Check if user is authenticated
- `user(): ?User` - Get authenticated user
- `id(): ?int` - Get authenticated user ID
- `userFromRequest(Request $request): ?User` - Get user from request

**Usage:**

```php
$auth = new Authentication();
if ($auth->attempt($username, $password)) {
    $user = $auth->user();
}
```

## Middleware

### AuthMiddleware

**Namespace:** `IsekaiPHP\Http\Middleware\AuthMiddleware`

**Methods:**

- `handle(Request $request, \Closure $next): Response` - Handle request

Redirects to `/login` if user is not authenticated.

### CSRFMiddleware

**Namespace:** `IsekaiPHP\Http\Middleware\CSRFMiddleware`

**Methods:**

- `handle(Request $request, \Closure $next): Response` - Handle request
- `static generateToken(): string` - Generate CSRF token
- `static getToken(): string` - Get CSRF token

## Helper Functions

Global helper functions (defined in `src/Core/helpers.php`):

### base_path

```php
function base_path(string $path = ''): string
```

Get base application path.

**Usage:**

```php
$path = base_path('storage/logs');
```

### auth

```php
function auth(): ?\IsekaiPHP\Models\User
```

Get authenticated user.

**Usage:**

```php
$user = auth();
```

### csrf_token

```php
function csrf_token(): string
```

Get CSRF token.

**Usage:**

```php
$token = csrf_token();
```

### csrf_field

```php
function csrf_field(): string
```

Generate CSRF hidden input field.

**Usage:**

```php
echo csrf_field();
```

### now

```php
function now($tz = null)
```

Get current Carbon datetime instance.

**Usage:**

```php
$now = now();
```

### vite_asset

```php
function vite_asset(string $path): string
```

Get Vite asset URL.

**Usage:**

```php
$url = vite_asset('resources/js/app.js');
```

### vite

```php
function vite(string $entry = 'resources/js/app.js'): string
```

Generate Vite asset tags.

**Usage:**

```blade
{!! vite() !!}
```

### view

```php
function view(string $view, array $data = []): string
```

Render view.

**Usage:**

```php
$html = view('index', ['data' => $value]);
```

## Models

Models extend `Illuminate\Database\Eloquent\Model`. See Laravel's Eloquent documentation for full API.

### User

**Namespace:** `IsekaiPHP\Models\User`

**Properties:**

- `protected $table = 'users'` - Table name
- `protected $fillable` - Mass-assignable fields
- `protected $hidden` - Hidden from JSON
- `protected $casts` - Attribute casts

**Usage:**

```php
$user = User::find(1);
$user = User::create(['username' => 'john', 'email' => 'john@example.com']);
```

---

For Eloquent ORM methods, see [Laravel's Eloquent documentation](https://laravel.com/docs/eloquent).

