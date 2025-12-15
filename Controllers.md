# Controllers

Controllers in IsekaiPHP organize your application logic and handle HTTP requests. They provide a clean separation between routing and business logic.

## Base Controller

All controllers extend the base `Controller` class (`src/Http/Controller.php`):

```13:120:src/Http/Controller.php
abstract class Controller
{
    /**
     * Return a view response
     *
     * @param string $view
     * @param array $data
     * @return Response
     */
    protected function view(string $view, array $data = []): Response
    {
        return new Response(View::render($view, $data));
    }

    /**
     * Return a JSON response
     *
     * @param array $data
     * @param int $status
     * @return Response
     */
    protected function json(array $data, int $status = 200): Response
    {
        return Response::json($data, $status);
    }

    /**
     * Redirect to a URL
     *
     * @param string $url
     * @param int $status
     * @return Response
     */
    protected function redirect(string $url, int $status = 302): Response
    {
        return Response::redirect($url, $status);
    }

    /**
     * Validate the request data
     *
     * @param Request $request
     * @param array $rules
     * @return array
     * @throws \Exception
     */
    protected function validate(Request $request, array $rules): array
    {
        // ... validation logic
    }
}
```

This base class provides helpful methods for common tasks.

## Creating Controllers

### Using the CLI

The easiest way to create a controller:

```bash
php isekai make:controller UserController
```

This creates `src/Http/Controllers/UserController.php` with a basic structure.

### Manual Creation

Create a controller manually:

```php
<?php

namespace IsekaiPHP\Http\Controllers;

use IsekaiPHP\Http\Controller;
use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class UserController extends Controller
{
    public function index(Request $request): Response
    {
        // Logic here
        return $this->view('users.index');
    }
}
```

### Nested Controllers

Create controllers in subdirectories:

```bash
php isekai make:controller Admin/UserController
```

This creates `src/Http/Controllers/Admin/UserController.php` with the proper namespace.

## Controller Methods

### Basic Method Structure

Controller methods receive a `Request` object and return a `Response`:

```php
public function index(Request $request): Response
{
    // Handle the request
    return $this->view('index');
}
```

### Accessing Route Parameters

Get route parameters from the request attributes:

```php
public function show(Request $request): Response
{
    $id = $request->attributes->get('id');
    // Use $id
}
```

### Accessing Input Data

Get form input and query parameters:

```php
public function store(Request $request): Response
{
    $name = $request->input('name');
    $email = $request->input('email');
    
    // Or get all input
    $data = $request->all();
}
```

## Helper Methods

### Returning Views

Use the `view()` method to render Blade templates:

```php
public function index(Request $request): Response
{
    return $this->view('users.index', [
        'users' => $users,
    ]);
}
```

### Returning JSON

Use the `json()` method for API responses:

```php
public function apiIndex(Request $request): Response
{
    return $this->json([
        'data' => $users,
        'status' => 'success'
    ]);
}
```

You can also specify HTTP status code:

```php
return $this->json(['error' => 'Not found'], 404);
```

### Redirecting

Use the `redirect()` method to redirect users:

```php
public function store(Request $request): Response
{
    // Process data
    return $this->redirect('/users');
}
```

Specify status code if needed:

```php
return $this->redirect('/users', 301); // Permanent redirect
```

## Validation

The base controller includes a `validate()` method:

```59:117:src/Http/Controller.php
    protected function validate(Request $request, array $rules): array
    {
        $data = $request->all();
        $errors = [];

        foreach ($rules as $field => $ruleString) {
            $rulesArray = explode('|', $ruleString);
            $value = $data[$field] ?? null;

            foreach ($rulesArray as $rule) {
                $ruleParts = explode(':', $rule);
                $ruleName = $ruleParts[0];
                $ruleValue = $ruleParts[1] ?? null;

                switch ($ruleName) {
                    case 'required':
                        if (empty($value) && $value !== '0') {
                            $errors[$field][] = "The {$field} field is required.";
                        }
                        break;

                    case 'email':
                        if (!empty($value) && !filter_var($value, FILTER_VALIDATE_EMAIL)) {
                            $errors[$field][] = "The {$field} must be a valid email address.";
                        }
                        break;

                    case 'min':
                        if (!empty($value) && strlen($value) < (int)$ruleValue) {
                            $errors[$field][] = "The {$field} must be at least {$ruleValue} characters.";
                        }
                        break;

                    case 'max':
                        if (!empty($value) && strlen($value) > (int)$ruleValue) {
                            $errors[$field][] = "The {$field} may not be greater than {$ruleValue} characters.";
                        }
                        break;

                    case 'confirmed':
                        $confirmField = $field . '_confirmation';
                        if (!isset($data[$confirmField]) || $value !== $data[$confirmField]) {
                            $errors[$field][] = "The {$field} confirmation does not match.";
                        }
                        break;
                }
            }
        }

        if (!empty($errors)) {
            $errorMessage = "Validation failed:\n";
            foreach ($errors as $field => $fieldErrors) {
                $errorMessage .= "  - {$field}: " . implode(' ', $fieldErrors) . "\n";
            }
            throw new \Exception($errorMessage);
        }

        return $data;
    }
```

**Usage:**

```php
public function store(Request $request): Response
{
    try {
        $validated = $this->validate($request, [
            'name' => 'required|min:3|max:255',
            'email' => 'required|email',
            'password' => 'required|min:8|confirmed',
        ]);
        
        // Use validated data
        // ...
        
    } catch (\Exception $e) {
        return $this->view('users.create', [
            'error' => $e->getMessage(),
        ]);
    }
}
```

**Available Rules:**
- `required` - Field must be present
- `email` - Must be valid email
- `min:value` - Minimum length
- `max:value` - Maximum length
- `confirmed` - Must match confirmation field (e.g., `password` must match `password_confirmation`)

## Dependency Injection

Controllers can use dependency injection via constructor:

```php
use IsekaiPHP\Auth\Authentication;

class UserController extends Controller
{
    protected Authentication $auth;

    public function __construct(Authentication $auth)
    {
        $this->auth = $auth;
    }

    public function index(Request $request): Response
    {
        $user = $this->auth->user();
        // ...
    }
}
```

The framework's container automatically resolves dependencies.

## Example Controller

Here's a complete example:

```php
<?php

namespace IsekaiPHP\Http\Controllers;

use IsekaiPHP\Http\Controller;
use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;
use IsekaiPHP\Models\User;

class UserController extends Controller
{
    /**
     * Display a listing of users
     */
    public function index(Request $request): Response
    {
        $users = User::all();
        return $this->view('users.index', ['users' => $users]);
    }

    /**
     * Show the form for creating a new user
     */
    public function create(Request $request): Response
    {
        return $this->view('users.create');
    }

    /**
     * Store a newly created user
     */
    public function store(Request $request): Response
    {
        try {
            $validated = $this->validate($request, [
                'username' => 'required|min:3|max:255',
                'email' => 'required|email',
                'password' => 'required|min:8',
            ]);

            $user = User::create([
                'username' => $validated['username'],
                'email' => $validated['email'],
                'password' => password_hash($validated['password'], PASSWORD_DEFAULT),
            ]);

            return $this->redirect('/users/' . $user->id);
        } catch (\Exception $e) {
            return $this->view('users.create', [
                'error' => $e->getMessage(),
            ]);
        }
    }

    /**
     * Display the specified user
     */
    public function show(Request $request): Response
    {
        $id = $request->attributes->get('id');
        $user = User::findOrFail($id);
        
        return $this->view('users.show', ['user' => $user]);
    }

    /**
     * Update the specified user
     */
    public function update(Request $request): Response
    {
        $id = $request->attributes->get('id');
        $user = User::findOrFail($id);

        try {
            $validated = $this->validate($request, [
                'username' => 'required|min:3|max:255',
                'email' => 'required|email',
            ]);

            $user->update($validated);
            return $this->redirect('/users/' . $user->id);
        } catch (\Exception $e) {
            return $this->view('users.edit', [
                'user' => $user,
                'error' => $e->getMessage(),
            ]);
        }
    }

    /**
     * Remove the specified user
     */
    public function destroy(Request $request): Response
    {
        $id = $request->attributes->get('id');
        $user = User::findOrFail($id);
        $user->delete();

        return $this->redirect('/users');
    }
}
```

## Best Practices

### Single Responsibility

Each controller should handle a single resource or feature area.

### Thin Controllers

Keep controllers thin—move business logic to models or service classes:

```php
// Good
public function store(Request $request): Response
{
    $user = UserService::create($request->all());
    return $this->redirect('/users/' . $user->id);
}

// Less ideal (too much logic in controller)
public function store(Request $request): Response
{
    // 50 lines of business logic here...
}
```

### RESTful Conventions

Follow RESTful naming conventions:
- `index()` - List all
- `show()` - Show one
- `create()` - Show create form
- `store()` - Save new
- `edit()` - Show edit form
- `update()` - Update existing
- `destroy()` - Delete

### Error Handling

Handle errors gracefully:

```php
public function show(Request $request): Response
{
    try {
        $user = User::findOrFail($id);
    } catch (\Exception $e) {
        return new Response('User not found', 404);
    }
    
    return $this->view('users.show', ['user' => $user]);
}
```

---

Next: Learn about [Authentication](Authentication) for user management.

