# Examples

Practical code examples and common use cases for IsekaiPHP.

## Basic Routing

### Simple Route

```php
// routes/web.php
$router->get('/hello', function (Request $request) {
    return new Response('Hello, World!');
});
```

### Route with Controller

```php
// routes/web.php
$router->get('/users', [UserController::class, 'index']);

// src/Http/Controllers/UserController.php
public function index(Request $request): Response
{
    return $this->view('users.index');
}
```

### Route Parameters

```php
// routes/web.php
$router->get('/users/{id}', [UserController::class, 'show']);

// src/Http/Controllers/UserController.php
public function show(Request $request): Response
{
    $id = $request->attributes->get('id');
    $user = User::find($id);
    return $this->view('users.show', ['user' => $user]);
}
```

## Authentication Examples

### Login Controller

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

    public function showLogin(Request $request): Response
    {
        // Redirect if already logged in
        if ($this->auth->check()) {
            return $this->redirect('/dashboard');
        }

        return $this->view('auth.login');
    }

    public function login(Request $request): Response
    {
        $username = $request->input('username');
        $password = $request->input('password');
        $remember = $request->input('remember', false);

        if ($this->auth->attempt($username, $password, $remember)) {
            return $this->redirect('/dashboard');
        }

        return $this->view('auth.login', [
            'error' => 'Invalid credentials'
        ]);
    }

    public function logout(Request $request): Response
    {
        $this->auth->logout();
        return $this->redirect('/login');
    }
}
```

### Protected Route

```php
// routes/web.php
use IsekaiPHP\Http\Middleware\AuthMiddleware;

$router->get('/dashboard', [DashboardController::class, 'index'])
    ->middleware([AuthMiddleware::class]);
```

### Checking Authentication in View

```blade
@if(auth())
    <p>Welcome, {{ auth()->username }}!</p>
    <a href="/logout">Logout</a>
@else
    <a href="/login">Login</a>
@endif
```

## CRUD Operations

### User CRUD Controller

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
     * List all users
     */
    public function index(Request $request): Response
    {
        $users = User::paginate(25);
        return $this->view('users.index', ['users' => $users]);
    }

    /**
     * Show create form
     */
    public function create(Request $request): Response
    {
        return $this->view('users.create');
    }

    /**
     * Store new user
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
                'error' => $e->getMessage()
            ]);
        }
    }

    /**
     * Show user
     */
    public function show(Request $request): Response
    {
        $id = $request->attributes->get('id');
        $user = User::findOrFail($id);
        return $this->view('users.show', ['user' => $user]);
    }

    /**
     * Show edit form
     */
    public function edit(Request $request): Response
    {
        $id = $request->attributes->get('id');
        $user = User::findOrFail($id);
        return $this->view('users.edit', ['user' => $user]);
    }

    /**
     * Update user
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
                'error' => $e->getMessage()
            ]);
        }
    }

    /**
     * Delete user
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

### Routes for CRUD

```php
// routes/web.php
$router->get('/users', [UserController::class, 'index']);
$router->get('/users/create', [UserController::class, 'create']);
$router->post('/users', [UserController::class, 'store']);
$router->get('/users/{id}', [UserController::class, 'show']);
$router->get('/users/{id}/edit', [UserController::class, 'edit']);
$router->put('/users/{id}', [UserController::class, 'update']);
$router->delete('/users/{id}', [UserController::class, 'destroy']);
```

## API Routes

### JSON API Endpoint

```php
// routes/api.php
use IsekaiPHP\Http\Middleware\CSRFMiddleware;

$router->get('/api/users', [UserController::class, 'apiIndex'])
    ->middleware([CSRFMiddleware::class]);
```

```php
// src/Http/Controllers/UserController.php
public function apiIndex(Request $request): Response
{
    $users = User::all();
    return $this->json([
        'success' => true,
        'data' => $users
    ]);
}
```

### JSON POST Endpoint

```php
// routes/api.php
$router->post('/api/users', [UserController::class, 'apiStore'])
    ->middleware([CSRFMiddleware::class]);
```

```php
public function apiStore(Request $request): Response
{
    try {
        $validated = $this->validate($request, [
            'username' => 'required|min:3',
            'email' => 'required|email',
        ]);

        $user = User::create($validated);

        return $this->json([
            'success' => true,
            'data' => $user
        ], 201);
    } catch (\Exception $e) {
        return $this->json([
            'success' => false,
            'error' => $e->getMessage()
        ], 400);
    }
}
```

## Custom Middleware

### Logging Middleware

```php
<?php

namespace IsekaiPHP\Http\Middleware;

use IsekaiPHP\Http\Request;
use IsekaiPHP\Http\Response;

class LogRequests
{
    public function handle(Request $request, \Closure $next): Response
    {
        $start = microtime(true);
        
        error_log("Request: {$request->getMethod()} {$request->getPathInfo()}");
        
        $response = $next($request);
        
        $duration = microtime(true) - $start;
        error_log("Response: {$response->getStatusCode()} ({$duration}s)");
        
        return $response;
    }
}
```

### Using Custom Middleware

```php
// routes/web.php
use IsekaiPHP\Http\Middleware\LogRequests;

$router->get('/admin', [AdminController::class, 'index'])
    ->middleware([AuthMiddleware::class, LogRequests::class]);
```

## Database Examples

### Query Examples

```php
// Get all
$users = User::all();

// Find by ID
$user = User::find(1);
$user = User::findOrFail(1);

// Where clauses
$users = User::where('active', true)->get();
$users = User::where('email', 'john@example.com')->first();

// Ordering
$users = User::orderBy('created_at', 'desc')->get();

// Pagination
$users = User::paginate(25);

// Create
$user = User::create([
    'username' => 'john',
    'email' => 'john@example.com',
    'password' => password_hash('secret', PASSWORD_DEFAULT),
]);

// Update
$user = User::find(1);
$user->username = 'jane';
$user->save();

// Delete
$user = User::find(1);
$user->delete();
```

### Migration Example

```php
<?php

use Illuminate\Database\Capsule\Manager as Capsule;
use Illuminate\Database\Schema\Blueprint;

Capsule::schema()->create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->timestamps();
});
```

## View Examples

### Extending Layout

```blade
{{-- views/users/index.blade.php --}}
@extends('layouts.app')

@section('title', 'Users')

@section('content')
<h1>Users</h1>
<table class="table">
    @foreach($users as $user)
        <tr>
            <td>{{ $user->username }}</td>
            <td>{{ $user->email }}</td>
        </tr>
    @endforeach
</table>
{{ $users->links() }}
@endsection
```

### Form with CSRF

```blade
{{-- views/users/create.blade.php --}}
@extends('layouts.app')

@section('content')
<form method="POST" action="/users">
    @csrf
    <input type="text" name="username" required>
    <input type="email" name="email" required>
    <button type="submit">Create</button>
</form>
@endsection
```

### Pagination

```blade
{{ $users->links() }}

{{-- Custom pagination view --}}
{{ $users->links('pagination.simple') }}
```

## Service Provider Pattern

### Creating a Service

```php
<?php

namespace App\Services;

class EmailService
{
    public function send($to, $subject, $body)
    {
        // Send email logic
    }
}
```

### Binding in Container

```php
// In routes/web.php or Application::__construct()
$container = $GLOBALS['app']->getContainer();
$container->singleton(EmailService::class);
```

### Using in Controller

```php
use App\Services\EmailService;

class UserController extends Controller
{
    public function __construct(EmailService $emailService)
    {
        $this->emailService = $emailService;
    }

    public function store(Request $request): Response
    {
        $user = User::create($request->all());
        $this->emailService->send($user->email, 'Welcome', 'Welcome!');
        return $this->redirect('/users');
    }
}
```

## Cache Examples

### Caching Database Queries

```php
public function index(Request $request): Response
{
    $users = cache()->remember('users:all', 3600, function() {
        return User::all();
    });

    return $this->view('users.index', ['users' => $users]);
}
```

### Cache Invalidation

```php
public function update(Request $request, $id): Response
{
    $user = User::find($id);
    $user->update($request->all());

    // Clear cache
    cache()->forget('users:all');
    cache()->forget("user:{$id}");

    return $this->redirect('/users');
}
```

## Event Examples

### User Registration Event

```php
// Dispatch event
$user = User::create($request->all());
event(new UserCreated($user));

// Listen to event
$events->listen(UserCreated::class, function($payload, $event) {
    if ($payload instanceof UserCreated) {
        // Send welcome email
        mail()->sendView(
            $payload->user->email,
            'Welcome!',
            'emails.welcome',
            ['user' => $payload->user]
        );
    }
});
```

## Mail Examples

### Welcome Email

```php
public function register(Request $request): Response
{
    $user = User::create($request->validated());

    mail()->sendView(
        $user->email,
        'Welcome to Our Platform!',
        'emails.welcome',
        ['name' => $user->name]
    );

    return $this->redirect('/login');
}
```

## Session Examples

### Flash Messages

```php
// Set flash message
session()->set('flash_message', 'User created successfully!');

// Display flash message
if (session()->has('flash_message')) {
    $message = session()->get('flash_message');
    session()->forget('flash_message');
    echo $message;
}
```

## Storage Examples

### File Upload

```php
public function upload(Request $request): Response
{
    $file = $request->file('image');
    $path = 'uploads/' . uniqid() . '.' . $file->getExtension();

    storage()->disk('public')->put($path, file_get_contents($file->getPathname()));

    $url = storage()->disk('public')->url($path);

    return response()->json(['url' => $url]);
}
```

## Logging Examples

### User Actions

```php
public function login(Request $request): Response
{
    logger()->info('User logged in', [
        'user_id' => $user->id,
        'ip' => $request->ip(),
    ]);

    return $this->redirect('/dashboard');
}
```

## Validation Examples

### FormRequest Validation

```php
class StoreUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => 'required|min:3|max:255',
            'email' => 'required|email|unique:users,email',
            'password' => 'required|min:8|confirmed',
        ];
    }
}

// Use in controller
public function store(StoreUserRequest $request): Response
{
    $user = User::create($request->validated());
    return response()->json($user);
}
```

## Module Examples

### Module Routes

```php
// modules/blog-module/routes/web.php
$router->get('/posts', [PostController::class, 'index']);
// Accessible at: /modules/blog-module/posts
```

## API Resource Examples

### User Resource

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
public function show($id): Response
{
    $user = User::find($id);
    return response()->json(UserResource::make($user));
}
```

---

These examples demonstrate common patterns in IsekaiPHP. For more details, refer to the specific documentation pages.

