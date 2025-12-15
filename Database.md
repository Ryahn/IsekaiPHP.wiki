# Database

IsekaiPHP uses Laravel's Eloquent ORM for database interactions. This provides a simple, expressive way to work with your database.

## Configuration

Database configuration is stored in `config/database.php`:

```1:21:config/database.php
<?php

return [
    'default' => env('DB_CONNECTION', 'mysql'),

    'connections' => [
        'mysql' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'torrent_db'),
            'username' => env('DB_USERNAME', 'root'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => 'utf8mb4',
            'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'strict' => true,
            'engine' => null,
        ],
    ],
];
```

Configure your database connection in `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

## Database Manager

The `DatabaseManager` class (`src/Database/DatabaseManager.php`) initializes Eloquent:

```16:37:src/Database/DatabaseManager.php
    public static function initialize(array $config): void
    {
        if (self::$capsule !== null) {
            return;
        }

        self::$capsule = new Capsule();

        $default = $config['default'] ?? 'mysql';
        $connection = $config['connections'][$default] ?? [];

        self::$capsule->addConnection($connection);

        // Set event dispatcher
        self::$capsule->setEventDispatcher(new Dispatcher(new Container()));

        // Make this Capsule instance available globally
        self::$capsule->setAsGlobal();

        // Boot Eloquent
        self::$capsule->bootEloquent();
    }
```

This is automatically called during application bootstrap.

## Migrations

Migrations are files that define your database schema. They're stored in `database/migrations/`.

### Creating Migrations

Use the CLI to create a migration:

```bash
php isekai make:migration create_posts_table
```

This creates a timestamped file like `database/migrations/2024_01_01_120000_create_posts_table.php`.

### Migration Structure

Migrations use Eloquent's schema builder:

```1:12:database/migrations/0000_00_00_000001_create_users_table.php
<?php

use Illuminate\Database\Capsule\Manager as Capsule;
use Illuminate\Database\Schema\Blueprint;

Capsule::schema()->create('users', function (Blueprint $table) {
    $table->id();
    $table->string('username')->unique();
    $table->string('email')->unique();
    $table->string('password');
    $table->timestamps();
});
```

### Running Migrations

Run all pending migrations:

```bash
php isekai migrate
```

This will:
- Create a `migrations` table if it doesn't exist
- Run all migrations that haven't been run yet
- Record them in the migrations table

### Fresh Migrations

Drop all tables and re-run migrations:

```bash
php isekai migrate:fresh
```

**Warning:** This will delete all data!

### Migration Methods

**Create Table:**

```php
Capsule::schema()->create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->timestamps();
});
```

**Modify Table:**

```php
Capsule::schema()->table('posts', function (Blueprint $table) {
    $table->string('slug')->after('title');
});
```

**Drop Table:**

```php
Capsule::schema()->dropIfExists('posts');
```

**Column Types:**

```php
$table->string('name');
$table->text('description');
$table->integer('age');
$table->boolean('active');
$table->decimal('price', 8, 2);
$table->date('published_at');
$table->timestamp('created_at');
$table->timestamps(); // created_at and updated_at
```

**Indexes:**

```php
$table->string('email')->unique();
$table->index('user_id');
```

**Foreign Keys:**

```php
$table->foreignId('user_id')->constrained()->onDelete('cascade');
```

## Models

Models extend Eloquent's `Model` class and represent database tables.

### Creating Models

Use the CLI:

```bash
php isekai make:model Post
```

This creates `src/Models/Post.php`.

### Model Example

```1:25:src/Models/User.php
<?php

namespace IsekaiPHP\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $table = 'users';

    protected $fillable = [
        'username',
        'email',
        'password',
    ];

    protected $hidden = [
        'password',
    ];

    protected $casts = [
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
    ];
}
```

### Model Properties

**Table Name:**

```php
protected $table = 'users'; // Defaults to pluralized class name
```

**Fillable Fields:**

Fields that can be mass-assigned:

```php
protected $fillable = ['username', 'email'];
```

**Hidden Fields:**

Fields hidden from JSON serialization:

```php
protected $hidden = ['password'];
```

**Casts:**

Automatically cast attributes:

```php
protected $casts = [
    'created_at' => 'datetime',
    'is_active' => 'boolean',
];
```

## Querying

### Retrieve All

```php
$users = User::all();
```

### Find by ID

```php
$user = User::find(1);
$user = User::findOrFail(1); // Throws exception if not found
```

### Where Clauses

```php
// Single where
$user = User::where('email', 'user@example.com')->first();

// Multiple where
$users = User::where('active', true)
    ->where('role', 'admin')
    ->get();

// Or where
$users = User::where('role', 'admin')
    ->orWhere('role', 'moderator')
    ->get();
```

### Ordering

```php
$users = User::orderBy('created_at', 'desc')->get();
```

### Limiting

```php
$users = User::take(10)->get();
$users = User::limit(10)->get();
```

### Pagination

```php
$users = User::paginate(25);
```

In views, use:

```blade
{{ $users->links() }}
```

### Aggregates

```php
$count = User::count();
$max = User::max('age');
$min = User::min('age');
$avg = User::avg('age');
$sum = User::sum('votes');
```

## Creating Records

### Create

```php
$user = User::create([
    'username' => 'john',
    'email' => 'john@example.com',
    'password' => password_hash('secret', PASSWORD_DEFAULT),
]);
```

### Save

```php
$user = new User();
$user->username = 'john';
$user->email = 'john@example.com';
$user->password = password_hash('secret', PASSWORD_DEFAULT);
$user->save();
```

### First Or Create

```php
$user = User::firstOrCreate(
    ['email' => 'john@example.com'],
    ['username' => 'john', 'password' => $hashedPassword]
);
```

## Updating Records

### Update

```php
$user = User::find(1);
$user->username = 'jane';
$user->save();

// Or mass update
User::where('id', 1)->update(['username' => 'jane']);
```

### Update Or Create

```php
User::updateOrCreate(
    ['email' => 'john@example.com'],
    ['username' => 'john']
);
```

## Deleting Records

### Delete

```php
$user = User::find(1);
$user->delete();

// Or
User::destroy(1);
User::destroy([1, 2, 3]);
```

### Soft Deletes

To enable soft deletes, add to migration:

```php
$table->softDeletes();
```

Add to model:

```php
use Illuminate\Database\Eloquent\SoftDeletes;

class User extends Model
{
    use SoftDeletes;
}
```

## Relationships

### One to Many

```php
// In User model
public function posts()
{
    return $this->hasMany(Post::class);
}

// In Post model
public function user()
{
    return $this->belongsTo(User::class);
}
```

**Usage:**

```php
$user = User::find(1);
$posts = $user->posts;

$post = Post::find(1);
$user = $post->user;
```

### Many to Many

```php
// In User model
public function roles()
{
    return $this->belongsToMany(Role::class);
}
```

## Query Builder

You can also use the query builder directly:

```php
use Illuminate\Database\Capsule\Manager as Capsule;

$users = Capsule::table('users')
    ->where('active', 1)
    ->get();
```

## Transactions

```php
use Illuminate\Database\Capsule\Manager as Capsule;

Capsule::beginTransaction();

try {
    // Database operations
    Capsule::commit();
} catch (\Exception $e) {
    Capsule::rollBack();
    throw $e;
}
```

## Best Practices

### Use Models

Prefer models over raw queries:

```php
// Good
$user = User::find(1);

// Less ideal
$user = Capsule::table('users')->where('id', 1)->first();
```

### Mass Assignment Protection

Use `$fillable` to protect against mass assignment:

```php
protected $fillable = ['username', 'email']; // Only these can be mass-assigned
```

### Eager Loading

Prevent N+1 queries with eager loading:

```php
$users = User::with('posts')->get();
```

### Use Migrations

Always use migrations to manage schema changes—never modify the database directly.

---

Next: Learn about [Middleware](Middleware) for request processing.

