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

### cache

```php
function cache(): \IsekaiPHP\Cache\CacheManager
```

Get cache manager instance.

**Usage:**

```php
cache()->put('key', 'value');
$value = cache()->get('key');
```

### logger

```php
function logger(?string $channel = null)
```

Get logger instance.

**Usage:**

```php
logger()->info('Message');
logger('daily')->error('Error');
```

### event

```php
function event(string $event, $payload = []): ?array
```

Dispatch an event.

**Usage:**

```php
event('user.created', ['user' => $user]);
```

### session

```php
function session(): \IsekaiPHP\Session\SessionManager
```

Get session manager instance.

**Usage:**

```php
session()->set('key', 'value');
$value = session()->get('key');
```

### storage

```php
function storage(?string $disk = null): \IsekaiPHP\Storage\StorageInterface
```

Get storage instance.

**Usage:**

```php
storage()->put('file.txt', 'contents');
storage()->disk('s3')->put('file.txt', 'contents');
```

### storage_path

```php
function storage_path(string $path = ''): string
```

Get storage path.

**Usage:**

```php
$path = storage_path('logs/app.log');
```

### mail

```php
function mail(): \IsekaiPHP\Mail\MailManager
```

Get mail manager instance.

**Usage:**

```php
mail()->send('user@example.com', 'Subject', 'Message');
```

## Cache Classes

### CacheManager

**Namespace:** `IsekaiPHP\Cache\CacheManager`

**Methods:**

- `driver(?string $driver = null): CacheInterface` - Get cache driver instance
- `get(string $key, $default = null)` - Get value from cache
- `put(string $key, $value, ?int $ttl = null): bool` - Store value in cache
- `remember(string $key, callable $callback, ?int $ttl = null)` - Get or store value
- `forget(string $key): bool` - Remove value from cache
- `flush(): bool` - Clear all cache
- `has(string $key): bool` - Check if key exists
- `extend(string $driver, callable $callback): void` - Register custom driver

**Usage:**

```php
$cache = $app->getCacheManager();
$cache->put('key', 'value', 3600);
$value = $cache->get('key');
```

## Event Classes

### EventDispatcher

**Namespace:** `IsekaiPHP\Events\EventDispatcher`

**Methods:**

- `listen(string $event, $listener): void` - Register event listener
- `subscribe($subscriber): void` - Subscribe to events
- `dispatch(string $event, $payload = []): ?array` - Dispatch event
- `forget(string $event): void` - Remove listeners for event
- `flush(): void` - Remove all listeners
- `hasListeners(string $event): bool` - Check if event has listeners

**Usage:**

```php
$events = $app->getEventDispatcher();
$events->listen('user.created', function($payload, $event) {
    // Handle event
});
$events->dispatch('user.created', ['user' => $user]);
```

### Event

**Namespace:** `IsekaiPHP\Events\Event`

Base class for event classes.

**Methods:**

- `__construct(array $data = [])` - Create event instance
- `getData(): array` - Get event data
- `get(string $key, $default = null)` - Get data value
- `set(string $key, $value): void` - Set data value
- `has(string $key): bool` - Check if data key exists

## Mail Classes

### MailManager

**Namespace:** `IsekaiPHP\Mail\MailManager`

**Methods:**

- `driver(?string $driver = null): MailInterface` - Get mail driver instance
- `send(string $to, string $subject, string $message, array $options = []): bool` - Send email
- `sendView(string $to, string $subject, string $view, array $data = [], array $options = []): bool` - Send email using view
- `extend(string $driver, callable $callback): void` - Register custom driver

**Usage:**

```php
$mail = $app->getMailManager();
$mail->send('user@example.com', 'Subject', 'Message');
```

## Session Classes

### SessionManager

**Namespace:** `IsekaiPHP\Session\SessionManager`

**Methods:**

- `get(string $key, $default = null)` - Get session value
- `set(string $key, $value): void` - Set session value
- `has(string $key): bool` - Check if key exists
- `forget(string $key): void` - Remove session value
- `all(): array` - Get all session data
- `flush(): void` - Clear all session data
- `regenerate(): void` - Regenerate session ID

**Usage:**

```php
$session = $app->getSessionManager();
$session->set('key', 'value');
$value = $session->get('key');
```

## Storage Classes

### StorageManager

**Namespace:** `IsekaiPHP\Storage\StorageManager`

**Methods:**

- `disk(?string $disk = null): StorageInterface` - Get storage disk instance
- `put(string $path, $contents, ?string $disk = null): bool` - Store file
- `get(string $path, ?string $disk = null): ?string` - Get file contents
- `exists(string $path, ?string $disk = null): bool` - Check if file exists
- `delete(string $path, ?string $disk = null): bool` - Delete file
- `copy(string $from, string $to, ?string $disk = null): bool` - Copy file
- `move(string $from, string $to, ?string $disk = null): bool` - Move file
- `url(string $path, ?string $disk = null): string` - Get file URL
- `extend(string $driver, callable $callback): void` - Register custom driver

**Usage:**

```php
$storage = $app->getStorageManager();
$storage->put('file.txt', 'contents');
$contents = $storage->get('file.txt');
```

## Logging Classes

### Logger

**Namespace:** `IsekaiPHP\Log\Logger`

Implements `Psr\Log\LoggerInterface`.

**Methods:**

- `channel(string $channel): LoggerInterface` - Get specific log channel
- `emergency(string $message, array $context = []): void` - Log emergency
- `alert(string $message, array $context = []): void` - Log alert
- `critical(string $message, array $context = []): void` - Log critical
- `error(string $message, array $context = []): void` - Log error
- `warning(string $message, array $context = []): void` - Log warning
- `notice(string $message, array $context = []): void` - Log notice
- `info(string $message, array $context = []): void` - Log info
- `debug(string $message, array $context = []): void` - Log debug

**Usage:**

```php
$logger = $app->getLogger();
$logger->info('User logged in', ['user_id' => 123]);
```

## Validation Classes

### Validator

**Namespace:** `IsekaiPHP\Http\Validation\Validator`

**Methods:**

- `static make(array $data, array $rules, array $messages = []): self` - Create validator
- `validate(): bool` - Validate data
- `fails(): bool` - Check if validation failed
- `errors(): array` - Get validation errors
- `first(string $field): ?string` - Get first error for field
- `get(string $field): array` - Get all errors for field
- `validated(): array` - Get validated data

**Usage:**

```php
$validator = Validator::make($request->all(), [
    'email' => 'required|email',
    'password' => 'required|min:8',
]);

if ($validator->fails()) {
    $errors = $validator->errors();
}
```

### FormRequest

**Namespace:** `IsekaiPHP\Http\Requests\FormRequest`

Extends `IsekaiPHP\Http\Request`.

**Abstract Methods:**

- `rules(): array` - Define validation rules
- `messages(): array` - Define custom error messages (optional)
- `authorize(): bool` - Check authorization (optional, defaults to true)

**Methods:**

- `validate(): bool` - Validate request
- `validated(): array` - Get validated data
- `getValidator(): Validator` - Get validator instance

**Usage:**

```php
class StoreUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'email' => 'required|email',
            'password' => 'required|min:8',
        ];
    }
}
```

## Module Classes

### ModuleManager

**Namespace:** `IsekaiPHP\Core\ModuleManager`

**Methods:**

- `discover(): array` - Discover modules
- `load(string $name): ?Module` - Load module
- `getModules(): array` - Get all loaded modules
- `getModule(string $name): ?Module` - Get module by name
- `isEnabled(string $name): bool` - Check if module is enabled
- `getModuleConfig(string $name, string $key): ?array` - Get module configuration

**Usage:**

```php
$moduleManager = $app->getModuleManager();
$modules = $moduleManager->getModules();
```

### Module

**Namespace:** `IsekaiPHP\Core\Module`

Base class for modules.

**Methods:**

- `register(Container $container): void` - Register module services
- `boot(Container $container): void` - Boot module
- `getPath(): string` - Get module path
- `getName(): string` - Get module name

### ServiceProvider

**Namespace:** `IsekaiPHP\Core\ServiceProvider`

Interface for service providers.

**Methods:**

- `register(Container $container): void` - Register services
- `boot(Container $container): void` - Boot services

## API Resource Classes

### Resource

**Namespace:** `IsekaiPHP\Http\Resources\Resource`

Base class for API resources.

**Abstract Methods:**

- `toArray(): array` - Transform resource to array

**Methods:**

- `static make($resource): static` - Create resource instance
- `static collection($resources): array` - Create collection of resources
- `protected get(string $key, $default = null)` - Get resource value
- `protected has(string $key): bool` - Check if resource has key

**Usage:**

```php
class UserResource extends Resource
{
    public function toArray(): array
    {
        return [
            'id' => $this->get('id'),
            'name' => $this->get('name'),
            'email' => $this->get('email'),
        ];
    }
}

// Use in controller
return response()->json(UserResource::make($user));
return response()->json(UserResource::collection($users));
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

