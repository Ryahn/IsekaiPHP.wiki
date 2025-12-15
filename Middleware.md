# Middleware

Middleware provides a mechanism to filter HTTP requests entering your application. They can perform actions before and after a request is handled.

## Overview

Middleware in IsekaiPHP sits between the router and controller, allowing you to:
- Authenticate users
- Protect against CSRF attacks
- Modify requests/responses
- Log requests
- Perform other pre/post-processing

## Built-in Middleware

IsekaiPHP includes two built-in middleware classes:

### AuthMiddleware

Requires an authenticated user. Redirects to `/login` if not authenticated.

```9:32:src/Http/Middleware/AuthMiddleware.php
class AuthMiddleware
{
    protected Authentication $auth;

    public function __construct(Authentication $auth)
    {
        $this->auth = $auth;
    }

    /**
     * Handle the request
     */
    public function handle(Request $request, \Closure $next): Response
    {
        if (!$this->auth->check()) {
            if ($request->expectsJson()) {
                return Response::json(['error' => 'Unauthorized'], 401);
            }
            return Response::redirect('/login');
        }

        return $next($request);
    }
}
```

**Usage:**

```php
$router->get('/dashboard', [DashboardController::class, 'index'])
    ->middleware([AuthMiddleware::class]);
```

### CSRFMiddleware

Protects against Cross-Site Request Forgery attacks.

```9:47:src/Http/Middleware/CSRFMiddleware.php
class CSRFMiddleware
{
    protected const TOKEN_KEY = '_token';

    /**
     * Start session if not started
     */
    protected function startSession(): void
    {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }
    }

    /**
     * Handle the request
     */
    public function handle(Request $request, \Closure $next): Response
    {
        $this->startSession();

        // Skip CSRF for GET, HEAD, OPTIONS requests
        if (in_array($request->getMethod(), ['GET', 'HEAD', 'OPTIONS'])) {
            return $next($request);
        }

        // Get token from request
        $token = $request->input(self::TOKEN_KEY) ?: $request->headers->get('X-CSRF-TOKEN');

        // Validate token
        if (!$token || !$this->validateToken($token)) {
            if ($request->expectsJson()) {
                return Response::json(['error' => 'CSRF token mismatch'], 419);
            }
            return new Response('CSRF token mismatch', 419);
        }

        return $next($request);
    }
```

**CSRF Token Generation:**

```61:80:src/Http/Middleware/CSRFMiddleware.php
    public static function generateToken(): string
    {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }

        if (!isset($_SESSION['_csrf_token'])) {
            $_SESSION['_csrf_token'] = bin2hex(random_bytes(32));
        }

        return $_SESSION['_csrf_token'];
    }

    /**
     * Get CSRF token
     */
    public static function getToken(): string
    {
        return self::generateToken();
    }
```

**In Blade Templates:**

```blade
<form method="POST" action="/submit">
    @csrf
    <!-- form fields -->
</form>
```

Or manually:

```blade
<form method="POST" action="/submit">
    {{ csrf_field() }}
    <!-- form fields -->
</form>
```

**For API Requests:**

Include the token in the `X-CSRF-TOKEN` header or as `_token` in the request body.

## Creating Custom Middleware

### Using the CLI

Create middleware using the CLI:

```bash
php isekai make:middleware CheckAge
```

This creates `src/Http/Middleware/CheckAge.php` with a basic structure.

### Middleware Structure

Middleware must implement a `handle()` method:

```php
<?php

namespace IsekaiPHP\Http\Middleware;

use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class CheckAge
{
    public function handle(Request $request, \Closure $next): Response
    {
        // Perform action before request
        
        $response = $next($request);
        
        // Perform action after request
        
        return $response;
    }
}
```

### Example: Logging Middleware

```php
<?php

namespace IsekaiPHP\Http\Middleware;

use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class LogRequests
{
    public function handle(Request $request, \Closure $next): Response
    {
        // Log request before processing
        error_log("Request: {$request->getMethod()} {$request->getPathInfo()}");
        
        $response = $next($request);
        
        // Log response after processing
        error_log("Response: {$response->getStatusCode()}");
        
        return $response;
    }
}
```

### Example: Rate Limiting Middleware

```php
<?php

namespace IsekaiPHP\Http\Middleware;

use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class RateLimit
{
    public function handle(Request $request, \Closure $next): Response
    {
        $ip = $request->getClientIp();
        $key = "rate_limit:{$ip}";
        
        // Check rate limit (pseudo-code)
        $count = $this->getRequestCount($key);
        
        if ($count > 100) {
            return new Response('Too many requests', 429);
        }
        
        $this->incrementRequestCount($key);
        
        return $next($request);
    }
    
    protected function getRequestCount(string $key): int
    {
        // Implementation here
        return 0;
    }
    
    protected function incrementRequestCount(string $key): void
    {
        // Implementation here
    }
}
```

## Using Middleware

### On Individual Routes

Apply middleware to a single route:

```php
use IsekaiPHP\Http\Middleware\AuthMiddleware;

$router->get('/dashboard', [DashboardController::class, 'index'])
    ->middleware([AuthMiddleware::class]);
```

### On Route Groups

Apply middleware to multiple routes:

```php
$router->group(['middleware' => [AuthMiddleware::class]], function($router) {
    $router->get('/dashboard', [DashboardController::class, 'index']);
    $router->get('/profile', [ProfileController::class, 'index']);
});
```

### Multiple Middleware

Apply multiple middleware:

```php
$router->get('/secure', [SecureController::class, 'index'])
    ->middleware([AuthMiddleware::class, CSRFMiddleware::class]);
```

Order matters—middleware runs in reverse order (last middleware wraps first).

## Middleware Execution Order

Middleware forms a pipeline:

```
Request → Middleware 1 → Middleware 2 → Controller → Response
```

The execution flow:

```135:166:src/Http/Router.php
    protected function runRoute(Route $route, Request $request): Response
    {
        // Merge group middleware
        $middleware = array_merge($this->groupMiddleware, $route->getMiddleware());

        // If no middleware, run action directly
        if (empty($middleware)) {
            return $this->runAction($route, $request);
        }

        // Run middleware in reverse order (last middleware wraps first)
        $next = function ($req) use ($route) {
            return $this->runAction($route, $req);
        };

        foreach (array_reverse($middleware) as $middlewareClass) {
            // Handle middleware with parameters (e.g., PermissionMiddleware::class . '@permission')
            if (is_string($middlewareClass) && strpos($middlewareClass, '@') !== false) {
                [$middlewareClass, $param] = explode('@', $middlewareClass, 2);
                $middlewareInstance = $this->container->make($middlewareClass, ['permission' => $param]);
            } else {
                $middlewareInstance = $this->container->make($middlewareClass);
            }

            $previousNext = $next;
            $next = function ($req) use ($middlewareInstance, $previousNext) {
                return $middlewareInstance->handle($req, $previousNext);
            };
        }

        return $next($request);
    }
```

## Middleware with Parameters

You can pass parameters to middleware using `@` syntax:

```php
$router->get('/admin', [AdminController::class, 'index'])
    ->middleware([PermissionMiddleware::class . '@admin']);
```

Then in your middleware:

```php
public function __construct(string $permission)
{
    $this->permission = $permission;
}
```

## Dependency Injection

Middleware can use dependency injection:

```php
class AuthMiddleware
{
    protected Authentication $auth;

    public function __construct(Authentication $auth)
    {
        $this->auth = $auth;
    }
}
```

The container automatically resolves dependencies.

## Short-Circuiting Requests

Middleware can stop request processing by returning early:

```php
public function handle(Request $request, \Closure $next): Response
{
    if (!$this->checkCondition()) {
        return new Response('Forbidden', 403);
    }
    
    return $next($request);
}
```

## Modifying Responses

Middleware can modify responses:

```php
public function handle(Request $request, \Closure $next): Response
{
    $response = $next($request);
    
    // Add header
    $response->headers->set('X-Custom-Header', 'value');
    
    return $response;
}
```

## Best Practices

### Single Responsibility

Each middleware should do one thing:

```php
// Good - focused on authentication
class AuthMiddleware { }

// Less ideal - does too much
class AuthAndRateLimitMiddleware { }
```

### Reusability

Make middleware reusable across different routes.

### Performance

Keep middleware lightweight—avoid heavy operations that slow down every request.

### Error Handling

Handle errors gracefully:

```php
public function handle(Request $request, \Closure $next): Response
{
    try {
        return $next($request);
    } catch (\Exception $e) {
        return new Response('Error occurred', 500);
    }
}
```

---

Next: Learn about [Views](Views) for templating.

