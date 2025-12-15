# Authentication

IsekaiPHP provides a simple authentication system for user login, logout, and session management.

## Overview

The authentication system is built around the `Authentication` class (`src/Auth/Authentication.php`), which handles:

- User login attempts
- Session management
- User retrieval
- Logout functionality

## Authentication Class

### Checking Authentication

Check if a user is authenticated:

```php
use IsekaiPHP\Auth\Authentication;

$auth = new Authentication();

if ($auth->check()) {
    // User is logged in
}
```

### Getting the Authenticated User

Retrieve the currently authenticated user:

```php
$auth = new Authentication();
$user = $auth->user();

if ($user) {
    echo $user->username;
}
```

Or use the helper function:

```php
$user = auth();

if ($user) {
    echo $user->username;
}
```

The `auth()` helper is available globally (defined in `src/Core/helpers.php`).

### Getting User ID

Get just the user ID:

```php
$auth = new Authentication();
$userId = $auth->id(); // Returns int or null
```

## Login

### Login Attempt

Attempt to login a user with username/email and password:

```25:37:src/Auth/Authentication.php
    public function attempt(string $username, string $password, bool $remember = false): bool
    {
        $this->startSession();

        $user = User::where('username', $username)->orWhere('email', $username)->first();

        if (!$user || !password_verify($password, $user->password)) {
            return false;
        }

        $this->login($user, $remember);
        return true;
    }
```

**Usage:**

```php
$auth = new Authentication();

if ($auth->attempt($username, $password)) {
    // Login successful
    return Response::redirect('/dashboard');
} else {
    // Login failed
    return $this->view('auth/login', ['error' => 'Invalid credentials']);
}
```

### Remember Me

Enable "remember me" functionality:

```php
$auth->attempt($username, $password, true); // Remember for 30 days
```

When remember is enabled, a cookie is set for 30 days (though database token validation is not yet implemented).

### Manual Login

Login a user directly (useful after registration):

```42:57:src/Auth/Authentication.php
    public function login(User $user, bool $remember = false): void
    {
        $this->startSession();

        $_SESSION[self::SESSION_KEY] = $user->id;

        // Regenerate session ID for security
        session_regenerate_id(true);

        if ($remember) {
            // Set remember me cookie (30 days)
            $token = bin2hex(random_bytes(32));
            // TODO: Store token in database and validate
            setcookie('remember_token', $token, time() + (30 * 24 * 60 * 60), '/', '', true, true);
        }
    }
```

```php
$user = User::find($userId);
$auth = new Authentication();
$auth->login($user);
```

## Logout

Logout the current user:

```62:74:src/Auth/Authentication.php
    public function logout(): void
    {
        $this->startSession();

        unset($_SESSION[self::SESSION_KEY]);

        // Destroy remember me cookie
        if (isset($_COOKIE['remember_token'])) {
            setcookie('remember_token', '', time() - 3600, '/', '', true, true);
        }

        session_destroy();
    }
```

**Usage:**

```php
$auth = new Authentication();
$auth->logout();
return Response::redirect('/login');
```

## Session Management

Sessions are managed automatically. The authentication system:

- Starts sessions when needed
- Regenerates session ID on login (security)
- Stores user ID in session
- Destroys session on logout

The session key used is `user_id`:

```10:10:src/Auth/Authentication.php
    protected const SESSION_KEY = 'user_id';
```

## Example: Login Controller

Here's a complete login controller implementation:

```php
<?php

namespace IsekaiPHP\Http\Controllers;

use IsekaiPHP\Auth\Authentication;
use IsekaiPHP\Http\Controller;
use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class AuthController extends Controller
{
    protected Authentication $auth;

    public function __construct()
    {
        $this->auth = new Authentication();
    }

    /**
     * Show the login form
     */
    public function showLogin(Request $request): Response
    {
        if ($this->auth->check()) {
            return $this->redirect('/');
        }

        return $this->view('auth/login');
    }

    /**
     * Handle login request
     */
    public function login(Request $request): Response
    {
        $username = $request->input('username');
        $password = $request->input('password');
        $remember = $request->input('remember', false);

        if ($this->auth->attempt($username, $password, $remember)) {
            return $this->redirect('/');
        }

        return $this->view('auth/login', [
            'error' => 'Invalid credentials',
        ]);
    }

    /**
     * Handle logout request
     */
    public function logout(Request $request): Response
    {
        $this->auth->logout();
        return $this->redirect('/login');
    }
}
```

## Protecting Routes

Use `AuthMiddleware` to protect routes. See [Middleware](Middleware) for details.

## User Model

The authentication system works with the `User` model (`src/Models/User.php`). Ensure your users table has:

- `id` - Primary key
- `username` - Unique username
- `email` - Unique email
- `password` - Hashed password (use `password_hash()`)

### Password Hashing

When creating users, hash passwords:

```php
$user = User::create([
    'username' => $username,
    'email' => $email,
    'password' => password_hash($password, PASSWORD_DEFAULT),
]);
```

The authentication system uses `password_verify()` to check passwords:

```31:31:src/Auth/Authentication.php
        if (!$user || !password_verify($password, $user->password)) {
```

## Login with Username or Email

The `attempt()` method accepts either username or email:

```29:29:src/Auth/Authentication.php
        $user = User::where('username', $username)->orWhere('email', $username)->first();
```

Users can login with either their username or email address.

## Security Considerations

### Session Security

- Session ID is regenerated on login (`session_regenerate_id(true)`)
- Sessions are PHP native sessions
- Ensure proper session configuration in `php.ini`

### Password Security

- Always hash passwords with `password_hash()`
- Use `PASSWORD_DEFAULT` algorithm
- Never store plain text passwords

### CSRF Protection

Use CSRF middleware on login forms. See [Middleware](Middleware) for details.

## Best Practices

### Check Authentication in Controllers

```php
public function dashboard(Request $request): Response
{
    $auth = new Authentication();
    
    if (!$auth->check()) {
        return Response::redirect('/login');
    }
    
    $user = $auth->user();
    // ...
}
```

### Use Middleware for Protection

Instead of checking in every controller, use `AuthMiddleware`:

```php
$router->get('/dashboard', [DashboardController::class, 'index'])
    ->middleware([AuthMiddleware::class]);
```

### Redirect After Login

Redirect authenticated users away from login page:

```php
public function showLogin(Request $request): Response
{
    $auth = new Authentication();
    if ($auth->check()) {
        return $this->redirect('/dashboard');
    }
    return $this->view('auth/login');
}
```

---

Next: Learn about [Database](Database) for working with user data.

