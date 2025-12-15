# Routing

The routing system in IsekaiPHP provides a clean and expressive way to define URLs and map them to controller actions or closures.

## Route Files

Routes are defined in two files:
- `routes/web.php` - Web routes (HTML responses)
- `routes/api.php` - API routes (JSON responses)

Both files have access to the router instance via `$GLOBALS['app']`:

```7:8:routes/web.php
/** @var \IsekaiPHP\Http\Router $router */
$router = $GLOBALS['app']->getRouter();
```

## Basic Routes

### GET Routes

Define a route that responds to GET requests:

```php
$router->get('/about', function (Request $request) {
    return new Response('About Us');
});
```

### POST Routes

Define a route that responds to POST requests:

```php
$router->post('/contact', function (Request $request) {
    $name = $request->input('name');
    // Process form submission
    return Response::redirect('/thank-you');
});
```

### Other HTTP Methods

Support for PUT, DELETE, and custom methods:

```php
$router->put('/users/{id}', [UserController::class, 'update']);
$router->delete('/users/{id}', [UserController::class, 'destroy']);
$router->match(['GET', 'POST'], '/form', [FormController::class, 'handle']);
```

## Route Parameters

### Required Parameters

Capture URL segments as parameters:

```php
$router->get('/users/{id}', function (Request $request) {
    $id = $request->attributes->get('id');
    // Use $id
});
```

When using controllers, parameters are automatically available:

```php
$router->get('/users/{id}', [UserController::class, 'show']);

// In UserController
public function show(Request $request): Response
{
    $id = $request->attributes->get('id');
    // ...
}
```

### Multiple Parameters

Capture multiple segments:

```php
$router->get('/posts/{category}/{slug}', [PostController::class, 'show']);
```

Access them via `$request->attributes->get('category')` and `$request->attributes->get('slug')`.

## Controller Actions

Instead of closures, use controller actions:

```11:17:routes/web.php
// Home page
$router->get('/', [HomeController::class, 'index']);

// Authentication routes
$router->get('/login', [AuthController::class, 'showLogin']);
$router->post('/login', [AuthController::class, 'login']);
$router->get('/logout', [AuthController::class, 'logout']);
$router->post('/logout', [AuthController::class, 'logout']);
```

The format is `[ControllerClass::class, 'methodName']`.

## Route Groups

Group routes to apply common attributes like prefixes and middleware:

### Prefix Groups

Apply a URL prefix to a group of routes:

```php
$router->group(['prefix' => '/admin'], function($router) {
    $router->get('/users', [AdminController::class, 'users']);
    $router->get('/settings', [AdminController::class, 'settings']);
});

// Results in: /admin/users, /admin/settings
```

### Middleware Groups

Apply middleware to multiple routes:

```php
$router->group(['middleware' => [AuthMiddleware::class]], function($router) {
    $router->get('/dashboard', [DashboardController::class, 'index']);
    $router->get('/profile', [ProfileController::class, 'index']);
});
```

### Combined Groups

Combine prefix and middleware:

```php
$router->group([
    'prefix' => '/admin',
    'middleware' => [AuthMiddleware::class]
], function($router) {
    $router->get('/users', [AdminController::class, 'users']);
});
```

## Middleware

### Route-Level Middleware

Apply middleware to individual routes using the `middleware()` method:

```10:10:routes/api.php
$router->post('/api/login', [AuthController::class, 'apiLogin'])->middleware([CSRFMiddleware::class]);
```

You can chain multiple middleware:

```php
$router->get('/secure', [SecureController::class, 'index'])
    ->middleware([AuthMiddleware::class, CSRFMiddleware::class]);
```

### Built-in Middleware

IsekaiPHP includes two built-in middleware classes:

- `AuthMiddleware` - Requires authenticated user
- `CSRFMiddleware` - Protects against CSRF attacks

See [Middleware](Middleware) for more details.

## Route Matching

Routes are matched in this order:

1. **Exact match** - Direct URI matches are checked first
2. **Parameter match** - Routes with parameters are checked next
3. **404** - If no match is found, a 404 response is returned

The route matching logic:

```23:46:src/Http/Route.php
    public function matches(string $uri, ?array &$params = null): bool
    {
        $pattern = preg_replace('/\{([^}]+)\}/', '([^/]+)', $this->uri);
        $pattern = '#^' . $pattern . '$#';

        if (preg_match($pattern, $uri, $matches)) {
            array_shift($matches);

            // Extract parameter names
            preg_match_all('/\{([^}]+)\}/', $this->uri, $paramNames);
            $paramNames = $paramNames[1];

            $params = [];
            foreach ($paramNames as $index => $name) {
                if (isset($matches[$index])) {
                    $params[$name] = $params[$name] = $matches[$index];
                }
            }

            return true;
        }

        return false;
    }
```

## Route Dispatching

When a request comes in, the router:

1. Checks the HTTP method
2. Matches the URI
3. Applies middleware (if any)
4. Executes the route action (controller method or closure)
5. Returns the response

The dispatch process:

```108:130:src/Http/Router.php
    public function dispatch(Request $request): Response
    {
        $method = $request->getMethod();
        $uri = $request->getPathInfo();

        // Try to find exact match first
        if (isset($this->routes[$method][$uri])) {
            $route = $this->routes[$method][$uri];
            return $this->runRoute($route, $request);
        }

        // Try to match with parameters
        foreach ($this->routes[$method] ?? [] as $route) {
            $params = [];
            if ($route->matches($uri, $params)) {
                $request->attributes->add($params);
                return $this->runRoute($route, $request);
            }
        }

        // Return 404
        return new Response('Not Found', 404);
    }
```

## Best Practices

### Use Controllers

Prefer controllers over closures for better organization:

```php
// Good
$router->get('/users', [UserController::class, 'index']);

// Less ideal for complex logic
$router->get('/users', function (Request $request) {
    // Complex logic here...
});
```

### Organize with Groups

Use route groups to organize related routes:

```php
$router->group(['prefix' => '/api/v1'], function($router) {
    $router->get('/users', [UserController::class, 'index']);
    $router->post('/users', [UserController::class, 'store']);
});
```

### RESTful Routes

Follow RESTful conventions:

```php
// Index
$router->get('/users', [UserController::class, 'index']);

// Show
$router->get('/users/{id}', [UserController::class, 'show']);

// Create form
$router->get('/users/create', [UserController::class, 'create']);

// Store
$router->post('/users', [UserController::class, 'store']);

// Edit form
$router->get('/users/{id}/edit', [UserController::class, 'edit']);

// Update
$router->put('/users/{id}', [UserController::class, 'update']);

// Delete
$router->delete('/users/{id}', [UserController::class, 'destroy']);
```

### Protect Routes

Use middleware to protect sensitive routes:

```php
$router->group(['middleware' => [AuthMiddleware::class]], function($router) {
    $router->get('/dashboard', [DashboardController::class, 'index']);
});
```

## Common Patterns

### Redirect Routes

```php
$router->get('/old-url', function () {
    return Response::redirect('/new-url');
});
```

### Conditional Redirects

```php
$router->get('/login', function (Request $request) {
    $auth = new Authentication();
    if ($auth->check()) {
        return Response::redirect('/dashboard');
    }
    return new Response(View::render('auth/login'));
});
```

### JSON API Routes

```php
$router->get('/api/data', function (Request $request) {
    return Response::json(['data' => 'value']);
});
```

---

Next: Learn about [Controllers](Controllers) to handle route actions.

