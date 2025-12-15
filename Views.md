# Views

IsekaiPHP uses Laravel's Blade templating engine for rendering views. Blade provides a powerful, elegant syntax for creating templates.

## Overview

Views are stored in the `views/` directory and use the `.blade.php` extension. The Blade engine is automatically initialized when the application boots.

## Rendering Views

### From Controllers

Use the `view()` method in controllers:

```php
public function index(Request $request): Response
{
    return $this->view('index', [
        'users' => $users,
        'title' => 'User List'
    ]);
}
```

### Direct Rendering

You can also render views directly:

```php
use IsekaiPHP\Core\View;

$html = View::render('index', ['data' => $value]);
```

Or using the global helper:

```php
$html = view('index', ['data' => $value]);
```

## View Paths

Views are located in the `views/` directory:

```
views/
├── layouts/
│   └── app.blade.php
├── index.blade.php
└── users/
    ├── index.blade.php
    └── show.blade.php
```

Reference views using dot notation:

```php
$this->view('users.index');  // views/users/index.blade.php
$this->view('users.show');   // views/users/show.blade.php
```

## Passing Data to Views

Pass data as the second parameter:

```php
return $this->view('users.show', [
    'user' => $user,
    'posts' => $posts,
]);
```

Access data in the view:

```blade
<h1>{{ $user->username }}</h1>
<p>Has {{ count($posts) }} posts</p>
```

## Blade Syntax

### Echoing Data

Display variables:

```blade
{{ $variable }}
```

The `{{ }}` syntax automatically escapes HTML for security:

```blade
{{ $user->name }}  <!-- Escaped -->
```

For unescaped output (use with caution):

```blade
{!! $htmlContent !!}
```

### Blade Directives

**If Statements:**

```blade
@if($user)
    <p>Welcome, {{ $user->username }}</p>
@else
    <p>Please login</p>
@endif
```

**Loops:**

```blade
@foreach($users as $user)
    <p>{{ $user->username }}</p>
@endforeach
```

**While Loop:**

```blade
@while($condition)
    <p>Looping</p>
@endwhile
```

**Foreach with Empty:**

```blade
@forelse($users as $user)
    <p>{{ $user->username }}</p>
@empty
    <p>No users found</p>
@endforelse
```

### Layouts

Use layouts to create consistent page structures.

**Define Layout** (`views/layouts/app.blade.php`):

```1:54:views/layouts/app.blade.php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1, minimum-scale=1, maximum-scale=5, user-scalable=1">
    <meta name="csrf-token" content="{{ csrf_token() }}">
    <title>@yield('title', 'IsekaiPHP')</title>
    
    <link rel="shortcut icon" type="image/x-icon" href="/favicon.ico">
    <link rel="icon" type="image/x-icon" href="/favicon.ico">

    <!-- Vite Assets -->
    {!! vite() !!}
    
    @stack('styles')
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand" href="/">IsekaiPHP</a>
            <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="/">Home</a>
                    </li>
                    @if(auth())
                        <li class="nav-item">
                            <a class="nav-link" href="/logout">Logout</a>
                        </li>
                    @else
                        <li class="nav-item">
                            <a class="nav-link" href="/login">Login</a>
                        </li>
                    @endif
                </ul>
            </div>
        </div>
    </nav>

    <div class="container mt-4">
        @yield('content')
    </div>

    <script>
        window.siteUrl = "{{ env('APP_URL', 'http://localhost') }}";
    </script>
    
    @stack('scripts')
</body>
</html>
```

**Extend Layout:**

```1:21:views/index.blade.php
@extends('layouts.app')

@section('title', 'Home - IsekaiPHP')

@section('content')
<div class="row">
    <div class="col-12">
        <div class="card shadow">
            <div class="card-body text-center">
                <h1 class="card-title">Welcome to IsekaiPHP</h1>
                <p class="card-text">A lightweight, Laravel-inspired micro framework for PHP.</p>
                @if(auth())
                    <p class="text-muted">You are logged in as <strong>{{ auth()->username }}</strong></p>
                @else
                    <a href="/login" class="btn btn-primary">Login</a>
                @endif
            </div>
        </div>
    </div>
</div>
@endsection
```

**Yield Content:**

```blade
@yield('content')
```

Or with default:

```blade
@yield('title', 'Default Title')
```

### Sections

Define content sections:

```blade
@section('sidebar')
    <p>Sidebar content</p>
@endsection
```

Include sections:

```blade
@yield('sidebar')
```

### Stacks

Push content to stacks (for CSS/JS):

```blade
@push('styles')
    <style>
        .custom { color: red; }
    </style>
@endpush
```

Include stacks in layout:

```blade
@stack('styles')
```

## Built-in Helpers

### CSRF Protection

**Token:**

```blade
{{ csrf_token() }}
```

**CSRF Field:**

```blade
@csrf
```

Or manually:

```blade
{{ csrf_field() }}
```

Which generates:

```html
<input type="hidden" name="_token" value="...">
```

### Authentication

Check if user is authenticated:

```blade
@if(auth())
    <p>Logged in as {{ auth()->username }}</p>
@else
    <p>Not logged in</p>
@endif
```

The `auth()` helper returns the authenticated user or `null`.

### Environment Variables

Access environment variables:

```blade
{{ env('APP_NAME') }}
```

## Global View Data

The framework automatically shares some data with all views:

```88:94:src/Core/View.php
        // Register global view composer for all views
        $factory->composer('*', function ($view) {
            $view->with('csrf_token', CSRFMiddleware::getToken());
            $view->with('auth', function () {
                $auth = new Authentication();
                return $auth->user();
            });
        });
```

### Manual Sharing

Share data with all views:

```php
use IsekaiPHP\Core\View;

View::share('siteName', 'My Site');
```

## Pagination

Blade includes pagination views. Paginate results:

```php
$users = User::paginate(25);
return $this->view('users.index', ['users' => $users]);
```

Display pagination links:

```blade
{{ $users->links() }}
```

Customize pagination view:

```blade
{{ $users->links('pagination.default') }}
```

Available pagination views:
- `pagination::default`
- `pagination::simple`
- `pagination::tailwind`

## Custom Directives

The framework registers a custom `@csrf` directive:

```47:50:src/Core/View.php
            // Register @csrf directive
            $compiler->directive('csrf', function () {
                return '<?php echo csrf_field(); ?>';
            });
```

## Best Practices

### Keep Views Simple

Views should primarily display data. Move complex logic to controllers or service classes.

### Use Layouts

Use layouts to avoid repeating HTML structure.

### Escape Output

Always use `{{ }}` for user input to prevent XSS attacks.

### Organize Views

Organize views in subdirectories by feature:

```
views/
├── users/
│   ├── index.blade.php
│   └── show.blade.php
├── posts/
│   ├── index.blade.php
│   └── show.blade.php
```

### Use Components

For reusable UI elements, create partial views:

```blade
@include('partials.alert', ['message' => 'Success!'])
```

Create `views/partials/alert.blade.php`:

```blade
<div class="alert alert-{{ $type ?? 'info' }}">
    {{ $message }}
</div>
```

---

Next: Learn about [Frontend Assets](Frontend-Assets) for CSS and JavaScript.

