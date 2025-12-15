# Validation

IsekaiPHP provides a comprehensive validation system for validating request data.

## Overview

The validation system includes:
- **Validator** - Standalone validator class
- **FormRequest** - Base class for form validation requests
- Support for common validation rules

## Basic Usage

### Using Validator Directly

```php
use IsekaiPHP\Http\Validation\Validator;

$validator = Validator::make($request->all(), [
    'name' => 'required|min:3|max:255',
    'email' => 'required|email',
    'age' => 'required|numeric|min:18',
]);

if ($validator->fails()) {
    $errors = $validator->errors();
    // Handle validation errors
}

// Get validated data
$data = $validator->validated();
```

### Using FormRequest

Create a FormRequest class:

```bash
php isekai make:request StoreUserRequest
```

This creates `src/Http/Requests/StoreUserRequest.php`:

```php
<?php

namespace IsekaiPHP\Http\Requests;

use IsekaiPHP\Http\Requests\FormRequest;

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

    public function authorize(): bool
    {
        // Add authorization logic
        return true;
    }
}
```

Use in controller:

```php
use IsekaiPHP\Http\Requests\StoreUserRequest;

public function store(StoreUserRequest $request)
{
    // Request is already validated
    $data = $request->validated();
    
    // Create user
    $user = User::create($data);
    
    return response()->json($user);
}
```

## Validation Rules

### Required

Field must be present and not empty.

```php
'name' => 'required',
```

### Email

Field must be a valid email address.

```php
'email' => 'required|email',
```

### Min / Max

String length or numeric value.

```php
'name' => 'min:3|max:255',
'age' => 'min:18|max:100',
```

### Numeric

Field must be numeric.

```php
'price' => 'required|numeric',
```

### Integer

Field must be an integer.

```php
'age' => 'required|integer',
```

### String

Field must be a string.

```php
'name' => 'required|string',
```

### Boolean

Field must be boolean (true, false, 1, 0, "1", "0", "true", "false").

```php
'terms' => 'required|boolean',
```

### Date

Field must be a valid date.

```php
'birthday' => 'required|date',
```

### URL

Field must be a valid URL.

```php
'website' => 'required|url',
```

### Unique

Field must be unique in the database table.

```php
'email' => 'required|email|unique:users,email',
```

### Confirmed

Field must match confirmation field (e.g., password_confirmation).

```php
'password' => 'required|min:8|confirmed',
```

### In

Field must be one of the listed values.

```php
'status' => 'required|in:active,inactive,pending',
```

### Not In

Field must not be one of the listed values.

```php
'role' => 'required|not_in:admin,super_admin',
```

### Regex

Field must match the regular expression.

```php
'phone' => 'required|regex:/^[0-9]{10}$/',
```

### Array

Field must be an array.

```php
'tags' => 'required|array',
```

### Between

Field must be between min and max.

```php
'age' => 'required|between:18,65',
'price' => 'required|between:10.00,100.00',
```

### Size

Field must be exactly the given size.

```php
'code' => 'required|size:6',  // String length or array count
```

## Multiple Rules

Combine multiple rules with pipe separator:

```php
'email' => 'required|email|unique:users,email|max:255',
```

## Custom Error Messages

### In Validator

```php
$validator = Validator::make($data, $rules, [
    'email.required' => 'Email address is required.',
    'email.email' => 'Please provide a valid email address.',
    'password.min' => 'Password must be at least 8 characters.',
]);
```

### In FormRequest

```php
public function messages(): array
{
    return [
        'email.required' => 'Email address is required.',
        'email.email' => 'Please provide a valid email address.',
        'password.min' => 'Password must be at least 8 characters.',
    ];
}
```

## FormRequest Methods

### Rules

```php
public function rules(): array
{
    return [
        'name' => 'required|min:3',
    ];
}
```

Define validation rules.

### Messages

```php
public function messages(): array
{
    return [
        'name.required' => 'Name is required.',
    ];
}
```

Define custom error messages.

### Authorize

```php
public function authorize(): bool
{
    return $this->user() && $this->user()->isAdmin();
}
```

Check if user is authorized to make the request.

## Validation Errors

### Get All Errors

```php
$errors = $validator->errors();
// Returns: ['email' => ['The email field is required.'], ...]
```

### Get Errors for Field

```php
$emailErrors = $validator->get('email');
// Returns: ['The email field is required.', 'The email must be valid.']
```

### Get First Error for Field

```php
$firstError = $validator->first('email');
// Returns: 'The email field is required.'
```

### Check if Validation Failed

```php
if ($validator->fails()) {
    // Handle errors
}
```

## Examples

### User Registration

```php
// FormRequest: StoreUserRequest.php
public function rules(): array
{
    return [
        'name' => 'required|min:3|max:255',
        'email' => 'required|email|unique:users,email',
        'password' => 'required|min:8|confirmed',
        'terms' => 'required|boolean',
    ];
}

public function messages(): array
{
    return [
        'password.confirmed' => 'Password confirmation does not match.',
        'terms.required' => 'You must accept the terms and conditions.',
    ];
}
```

### Product Update

```php
// FormRequest: UpdateProductRequest.php
public function rules(): array
{
    return [
        'name' => 'required|min:3|max:255',
        'description' => 'required|min:10',
        'price' => 'required|numeric|min:0',
        'category_id' => 'required|integer|exists:categories,id',
        'tags' => 'array',
        'status' => 'required|in:active,inactive',
    ];
}
```

### API Request Validation

```php
// FormRequest handles JSON response automatically
public function store(StoreUserRequest $request)
{
    // If validation fails, JSON response is returned automatically
    $user = User::create($request->validated());
    return response()->json($user, 201);
}
```

### Conditional Validation

```php
$rules = [
    'email' => 'required|email',
];

if ($request->has('change_password')) {
    $rules['password'] = 'required|min:8|confirmed';
}

$validator = Validator::make($request->all(), $rules);
```

### Dynamic Rules

```php
public function rules(): array
{
    $userId = $this->route('id');
    
    return [
        'email' => 'required|email|unique:users,email,' . $userId,
    ];
}
```

## Validation in Controllers

### Direct Validation

```php
public function store(Request $request)
{
    $validator = Validator::make($request->all(), [
        'name' => 'required|min:3',
        'email' => 'required|email',
    ]);

    if ($validator->fails()) {
        return response()->json([
            'errors' => $validator->errors()
        ], 422);
    }

    // Proceed with validated data
    $data = $validator->validated();
}
```

### FormRequest Validation

```php
use IsekaiPHP\Http\Requests\StoreUserRequest;

public function store(StoreUserRequest $request)
{
    // Already validated
    $user = User::create($request->validated());
    return response()->json($user);
}
```

## Best Practices

### Use FormRequest for Complex Validation

```php
// Good - Centralized validation logic
class StoreUserRequest extends FormRequest
{
    public function rules(): array { /* ... */ }
}

// Less ideal - Validation in controller
public function store(Request $request)
{
    $this->validate($request, [/* rules */]);
}
```

### Include Custom Messages

Provide clear, user-friendly error messages:

```php
public function messages(): array
{
    return [
        'email.required' => 'Please provide your email address.',
        'email.email' => 'Please provide a valid email address.',
    ];
}
```

### Validate Early

Validate in FormRequest or at the start of controller method:

```php
public function store(StoreUserRequest $request)
{
    // Validation happens automatically
    // Proceed with business logic
}
```

### Use Appropriate Rules

```php
// Good - Specific rules
'email' => 'required|email|unique:users,email',

// Less ideal - Too generic
'email' => 'required',
```

### Authorize Requests

Use `authorize()` method for authorization checks:

```php
public function authorize(): bool
{
    return $this->user() && $this->user()->can('create', User::class);
}
```

---

Next: Check out [Examples](Examples) for more validation examples.

