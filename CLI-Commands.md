# CLI Commands

IsekaiPHP includes a Laravel-inspired CLI tool (`isekai`) that provides commands for common development tasks.

## Usage

Run commands using:

```bash
php isekai <command> [options]
```

List all available commands:

```bash
php isekai
```

## Database Commands

### Migrate

Run pending database migrations:

```bash
php isekai migrate
```

This command:
- Creates a `migrations` table if it doesn't exist
- Runs all migrations that haven't been executed yet
- Records executed migrations in the migrations table

### Migrate Fresh

Drop all tables and re-run all migrations:

```bash
php isekai migrate:fresh
```

**Warning:** This will delete all data in your database!

This command:
- Drops all tables (except `migrations`)
- Clears the migrations table
- Re-runs all migrations from scratch

## Key Generation

### Generate Application Key

Generate a secure application key:

```bash
php isekai key:generate
```

This command:
- Generates a random 32-byte key
- Encodes it in base64 format
- Automatically adds/updates `APP_KEY` in your `.env` file

**Example output:**
```
Application key generated:
base64:abc123def456...

Add this to your .env file:
APP_KEY=base64:abc123def456...

✓ Added to .env file
```

## Development Server

### Serve

Start the PHP development server:

```bash
php isekai serve
```

**Options:**

- `--host=<host>` - Specify the host (default: `127.0.0.1`)
- `--port=<port>` - Specify the port (default: `8000`)

**Examples:**

```bash
# Start on default host and port
php isekai serve

# Start on specific host
php isekai serve --host=0.0.0.0

# Start on specific port
php isekai serve --port=8080

# Start on specific host and port
php isekai serve --host=0.0.0.0 --port=8080
```

This command:
- Starts PHP's built-in development server
- Uses `public/` as the document root
- Automatically routes requests through `public/index.php`
- Accessible at `http://127.0.0.1:8000` by default

**Note:** This is for development only. Use a proper web server (Nginx, Apache) in production.

## Make Commands

The make commands help you quickly generate boilerplate code.

### Make Controller

Create a new controller class:

```bash
php isekai make:controller UserController
```

This creates `src/Http/Controllers/UserController.php` with a basic structure.

**Nested Controllers:**

Create controllers in subdirectories:

```bash
php isekai make:controller Admin/UserController
```

This creates `src/Http/Controllers/Admin/UserController.php` with the proper namespace.

**Options:**

- `-m` or `--model=NAME` - Also create a model
- `-d` or `--migration=NAME` - Also create a migration

**Examples:**

```bash
# Create controller only
php isekai make:controller UserController

# Create controller and model
php isekai make:controller UserController -m

# Create controller with custom model name
php isekai make:controller UserController --model=Account

# Create controller and migration
php isekai make:controller UserController -d

# Create controller, model, and migration
php isekai make:controller UserController -m -d
```

**Example output:**
```
✓ Controller created: src/Http/Controllers/UserController.php
✓ Model created: src/Models/User.php
✓ Migration created: database/migrations/2024_01_01_120000_create_users_table.php
```

### Make Model

Create a new Eloquent model:

```bash
php isekai make:model Post
```

This creates `src/Models/Post.php` with:
- Proper namespace
- Table name (pluralized)
- Fillable array
- Hidden array
- Timestamps casts

**Options:**

- `-c` or `--controller=NAME` - Also create a controller
- `-m` or `--migration=NAME` - Also create a migration

**Examples:**

```bash
# Create model only
php isekai make:model Post

# Create model and controller
php isekai make:model Post -c

# Create model with custom controller name
php isekai make:model Post --controller=BlogController

# Create model and migration
php isekai make:model Post -m

# Create model, controller, and migration
php isekai make:model Post -c -m
```

**Example output:**
```
✓ Model created: src/Models/Post.php
✓ Controller created: src/Http/Controllers/PostController.php
✓ Migration created: database/migrations/2024_01_01_120000_create_posts_table.php
```

### Make Middleware

Create a new middleware class:

```bash
php isekai make:middleware CheckAge
```

This creates `src/Http/Middleware/CheckAge.php` with a basic `handle()` method.

**Example output:**
```
✓ Middleware created: src/Http/Middleware/CheckAge.php
```

### Make Migration

Create a new migration file:

```bash
php isekai make:migration create_posts_table
```

This creates a timestamped migration file like:
```
database/migrations/2024_01_01_120000_create_posts_table.php
```

**Migration naming conventions:**

The command tries to detect table names from migration names:

- `create_posts_table` → table: `posts`
- `add_status_to_posts_table` → table: `posts`
- `drop_comments_from_posts_table` → table: `posts`

**Example output:**
```
✓ Migration created: database/migrations/2024_01_01_120000_create_posts_table.php
```

## Stubs

Make commands use stub files from the `stubs/` directory:

- `controller.stub` - Controller template
- `model.stub` - Model template
- `middleware.stub` - Middleware template
- `migration.stub` - Migration template

These stubs use placeholders that are replaced during generation:
- `{{CLASS_NAME}}` - Class name
- `{{TABLE_NAME}}` - Table name (for models/migrations)
- `{{NAMESPACE}}` - Namespace

## Command Implementation

The CLI tool is implemented in `isekai` (root of project). It handles:

1. Command parsing
2. Bootstrap application (for database commands)
3. File generation (for make commands)
4. Error handling

### Database Command Flow

```php
// Bootstrap application
Config::load($basePath);
DatabaseManager::initialize($dbConfig);

// Run migrations
// ...
```

### Make Command Flow

```php
// Parse command arguments
$makeType = $parts[1]; // controller, model, middleware, migration
$name = $argv[2];

// Load stub
$stub = file_get_contents(__DIR__ . '/stubs/' . $makeType . '.stub');

// Replace placeholders
$stub = str_replace('{{CLASS_NAME}}', $className, $stub);

// Write file
file_put_contents($filePath, $stub);
```

## Error Handling

The CLI provides helpful error messages:

**Missing name:**
```
Error: Name is required for make:controller
Usage: php isekai make:controller <name>
```

**File already exists:**
```
Error: Controller UserController already exists.
```

**Unknown command:**
```
Unknown command: invalid
```

## Best Practices

### Use Make Commands

Use make commands instead of creating files manually to ensure consistency:

```bash
# Good
php isekai make:controller UserController

# Less ideal
# Manually create the file
```

### Migration Names

Use descriptive migration names:

```bash
# Good
php isekai make:migration create_posts_table
php isekai make:migration add_published_at_to_posts_table

# Less descriptive
php isekai make:migration posts
php isekai make:migration update_posts
```

### Naming Conventions

Follow PSR-4 naming conventions:

- **Controllers:** PascalCase (e.g., `UserController`)
- **Models:** PascalCase, singular (e.g., `User`, `Post`)
- **Middleware:** PascalCase (e.g., `AuthMiddleware`)
- **Migrations:** snake_case with descriptive names

### Run Migrations Frequently

Run migrations regularly to catch issues early:

```bash
php isekai migrate
```

### Backup Before Migrate Fresh

Always backup your database before running `migrate:fresh`:

```bash
# Backup database first!
php isekai migrate:fresh
```

## Troubleshooting

### Permission Errors

If you get permission errors, ensure the CLI file is executable:

```bash
chmod +x isekai
```

### Missing Dependencies

Ensure all dependencies are installed:

```bash
composer install
```

### Migration Errors

If migrations fail:
- Check database connection in `.env`
- Verify database exists
- Check user permissions

---

Next: Learn about [Configuration](Configuration) for application settings.

