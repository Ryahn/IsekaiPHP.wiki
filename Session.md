# Session

IsekaiPHP provides session management with support for multiple session drivers.

## Overview

The session system supports multiple drivers:
- **File** - Stores sessions in files (default)
- **Database** - Stores sessions in database
- **Cookie** - Stores sessions in encrypted cookies

## Configuration

Session configuration is in `config/session.php`:

```php
return [
    'driver' => env('SESSION_DRIVER', 'file'),
    'lifetime' => env('SESSION_LIFETIME', 120), // minutes
    
    'stores' => [
        'file' => [
            'driver' => 'file',
            'path' => __DIR__ . '/../storage/sessions',
            'lifetime' => 7200, // seconds
        ],
        
        'database' => [
            'driver' => 'database',
            'table' => 'sessions',
            'lifetime' => 7200,
        ],
        
        'cookie' => [
            'driver' => 'cookie',
            'name' => 'isekaiphp_session',
            'lifetime' => 7200,
            'path' => '/',
            'domain' => env('SESSION_DOMAIN', null),
            'secure' => env('SESSION_SECURE', false),
            'http_only' => true,
            'encryption_key' => env('APP_KEY', 'change-this-key'),
        ],
    ],
];
```

Set the driver in `.env`:

```env
SESSION_DRIVER=file
SESSION_LIFETIME=120
SESSION_DOMAIN=
SESSION_SECURE=false
```

## Basic Usage

### Using the Helper Function

```php
// Get session value
$value = session()->get('key');
$value = session()->get('key', 'default');

// Set session value
session()->set('key', 'value');

// Check if exists
if (session()->has('key')) {
    // ...
}

// Remove session value
session()->forget('key');

// Get all session data
$all = session()->all();

// Clear all session data
session()->flush();
```

### Using SessionManager

```php
use IsekaiPHP\Session\SessionManager;

$session = $app->getSessionManager();
$session->set('key', 'value');
$value = $session->get('key');
```

## Session Methods

### Get

```php
// Get value or default
$value = session()->get('key', 'default');
```

### Set

```php
// Set value
session()->set('key', 'value');
```

### Has

```php
// Check if key exists
if (session()->has('key')) {
    // ...
}
```

### Forget

```php
// Remove key
session()->forget('key');
```

### All

```php
// Get all session data
$all = session()->all();
```

### Flush

```php
// Clear all session data
session()->flush();
```

### Regenerate

```php
// Regenerate session ID
session()->regenerate();
```

## Session Drivers

### File Driver (Default)

Stores sessions as files in the storage directory.

**Configuration:**

```php
'file' => [
    'driver' => 'file',
    'path' => __DIR__ . '/../storage/sessions',
    'lifetime' => 7200, // seconds
],
```

**Pros:**
- Simple and fast
- No database required
- Works out of the box

**Cons:**
- Not suitable for load-balanced setups
- Can accumulate files over time

### Database Driver

Stores sessions in the database. Requires a `sessions` table.

**Configuration:**

```php
'database' => [
    'driver' => 'database',
    'table' => 'sessions',
    'lifetime' => 7200, // seconds
],
```

**Migration:**

Create a migration for the sessions table:

```php
Schema::create('sessions', function ($table) {
    $table->string('id')->primary();
    $table->text('data');
    $table->integer('last_activity');
});
```

**Pros:**
- Works across multiple servers
- Centralized session storage
- Easy to monitor

**Cons:**
- Requires database connection
- Slightly slower than file storage

### Cookie Driver

Stores sessions in encrypted cookies.

**Configuration:**

```php
'cookie' => [
    'driver' => 'cookie',
    'name' => 'isekaiphp_session',
    'lifetime' => 7200,
    'path' => '/',
    'domain' => env('SESSION_DOMAIN', null),
    'secure' => env('SESSION_SECURE', false),
    'http_only' => true,
    'encryption_key' => env('APP_KEY', 'change-this-key'),
],
```

**Environment Variables:**

```env
SESSION_DRIVER=cookie
SESSION_DOMAIN=example.com
SESSION_SECURE=true  # HTTPS only
APP_KEY=your-encryption-key
```

**Pros:**
- Stateless
- No server-side storage
- Works across domains (with proper configuration)

**Cons:**
- Limited storage size (4KB cookie limit)
- Must encrypt/decrypt on every request
- Sensitive to network issues

**⚠️ Security:** Always set `SESSION_SECURE=true` in production to use HTTPS only.

## Examples

### Storing User Data

```php
// After login
session()->set('user_id', $user->id);
session()->set('user_name', $user->name);

// Retrieve
$userId = session()->get('user_id');
$userName = session()->get('user_name');
```

### Flash Messages

```php
// Set flash message
session()->set('flash_message', 'Operation successful!');

// Display and clear
if (session()->has('flash_message')) {
    $message = session()->get('flash_message');
    session()->forget('flash_message');
    echo $message;
}
```

### Shopping Cart

```php
// Add item to cart
$cart = session()->get('cart', []);
$cart[] = $item;
session()->set('cart', $cart);

// Get cart
$cart = session()->get('cart', []);

// Clear cart
session()->forget('cart');
```

### Remember Me

```php
// Set remember me
session()->set('remember_me', true);
session()->set('user_id', $user->id);

// Check remember me
if (session()->has('remember_me') && session()->get('remember_me')) {
    // Extend session lifetime
}
```

## Session Lifecycle

Sessions are automatically started when the SessionManager is instantiated. The session ID is managed automatically.

### Regenerating Session ID

For security, regenerate session ID after login:

```php
// After successful login
session()->regenerate();
session()->set('user_id', $user->id);
```

## Session Lifetime

Sessions expire after the configured lifetime (in minutes or seconds depending on driver).

**File/Database:** Lifetime in seconds
**Cookie:** Lifetime in seconds

Configure in `.env`:

```env
SESSION_LIFETIME=120  # 2 hours
```

## Best Practices

### Use Appropriate Driver

- **Single server:** File driver
- **Multiple servers:** Database driver
- **Stateless API:** Cookie driver

### Regenerate Session ID

Always regenerate session ID after authentication:

```php
session()->regenerate();
```

### Secure Cookies

In production, use secure cookies:

```env
SESSION_DRIVER=cookie
SESSION_SECURE=true
SESSION_DOMAIN=yourdomain.com
```

### Clear Sensitive Data

Clear sensitive session data when done:

```php
session()->forget('password_reset_token');
session()->forget('csrf_token');
```

### Store Minimal Data

Don't store large objects in sessions. Store only identifiers:

```php
// Good
session()->set('user_id', $user->id);

// Less ideal
session()->set('user', $user); // Stores entire object
```

---

Next: Learn about [Storage](Storage) for file storage operations.

