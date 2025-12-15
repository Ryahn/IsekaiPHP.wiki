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

### Database Backup

Backup your database:

```bash
php isekai db:backup
```

**Options:**

- `--file=<filename>` - Specify custom backup filename
- `--max=<number>` - Keep only the N most recent backups (auto-cleanup)
- `--tables=<table1,table2,...>` - Backup specific tables only
- `--compression=<zip|tar>` - Compress backup (ZIP or TAR.GZ format)
- `--docker` - Use Docker Compose for database backup

**Features:**

- **Multi-Database Support:** MySQL, PostgreSQL, and SQLite
- **Table-Specific Backups:** Backup only selected tables
- **Compression:** ZIP and TAR.GZ compression support
- **Automatic Cleanup:** Remove old backups with `--max` option
- **Docker Integration:** Works with Docker Compose environments
- **File Size Reporting:** Displays backup file size

**Examples:**

```bash
# Basic backup (saves to database/backups/)
php isekai db:backup

# Backup with custom filename
php isekai db:backup --file=my_backup.sql

# Backup specific tables
php isekai db:backup --tables=users,posts

# Backup with ZIP compression
php isekai db:backup --compression=zip

# Backup with TAR.GZ compression
php isekai db:backup --compression=tar

# Backup and keep only 10 most recent backups
php isekai db:backup --max=10

# Backup using Docker Compose
php isekai db:backup --docker

# Combined options: backup with compression, cleanup, and Docker
php isekai db:backup --compression=zip --max=5 --docker
```

**Backup Location:**

Backups are stored in `database/backups/` directory with the format:
```
{database_name}_{timestamp}.sql
```

Example: `mydb_2024-01-15_143022.sql`

**Compression:**

When using compression, the SQL file is compressed and the original SQL file is removed:
- `--compression=zip` creates a `.zip` file
- `--compression=tar` creates a `.tar.gz` file

**Automatic Cleanup:**

The `--max` option automatically removes older backups, keeping only the specified number of most recent backups. This helps manage disk space.

```bash
# Keep only 5 most recent backups
php isekai db:backup --max=5
```

**Docker Support:**

When using `--docker`, the command connects to the database through Docker Compose. This is useful when your database is running in a container:

```bash
php isekai db:backup --docker
```

The command automatically detects whether to use `docker-compose` or `docker compose` command.

**File Size Reporting:**

After backup completion, the command displays the backup file size in a human-readable format (B, KB, or MB).

**Example output:**
```
Backing up database: myapp_db
Driver: mysql
✓ Backup created successfully: database/backups/myapp_db_2024-01-15_143022.sql.zip
  Size: 2.5 MB
```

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

### Make Request

Create a new form request class:

```bash
php isekai make:request StoreUserRequest
```

This creates `src/Http/Requests/StoreUserRequest.php` with validation rules.

**Example output:**
```
✓ Request created: src/Http/Requests/StoreUserRequest.php
```

### Make Event

Create a new event class:

```bash
php isekai make:event UserCreated
```

This creates `src/Events/UserCreated.php`.

**Example output:**
```
✓ Event created: src/Events/UserCreated.php
```

### Make Listener

Create a new event listener class:

```bash
php isekai make:listener SendWelcomeEmail
```

This creates `src/Events/Listeners/SendWelcomeEmail.php`.

**Example output:**
```
✓ Listener created: src/Events/Listeners/SendWelcomeEmail.php
```

## Module Commands

### Module Make

Create a new module:

```bash
php isekai module:make blog-module
```

This creates a complete module structure in `modules/blog-module/` with:
- `module.json` manifest file
- `src/Module.php` base module class
- `src/ServiceProvider.php` service provider
- `routes/web.php` and `routes/api.php` route files
- `views/`, `migrations/`, `config/`, `assets/` directories
- `composer.json` for module dependencies

**Example output:**
```
✓ Module created: modules/blog-module/
  Use 'php isekai module:install blog-module' to install dependencies.
  Use 'php isekai module:publish blog-module' to publish assets.
```

### Module List

List all installed modules:

```bash
php isekai module:list
```

Shows:
- Module name and display name
- Version
- Status (enabled/disabled)
- Dependencies

**Example output:**
```
Installed Modules:
  test-module (TestModule Module) v1.0.0 - Enabled
    Dependencies: None
  mail-module (MailModule Module) v1.0.0 - Enabled
    Dependencies: None
```

### Module Enable

Enable a module:

```bash
php isekai module:enable test-module
```

Updates `config/modules.php` to remove the module from the disabled list.

### Module Disable

Disable a module:

```bash
php isekai module:disable test-module
```

Adds the module to the disabled list in `config/modules.php`.

### Module Install

Install a module's Composer dependencies:

```bash
php isekai module:install test-module
```

Runs `composer install` in the module's directory.

### Module Install All

Install dependencies for all modules:

```bash
php isekai module:install-all
```

Loops through all modules and installs their dependencies.

### Module Publish

Publish a module's assets to the public directory:

```bash
php isekai module:publish test-module
```

Copies assets from `modules/test-module/assets/` to `public/modules/test-module/`.

**Options:**

- `--force` - Force republish even if assets already exist

**Example:**

```bash
php isekai module:publish test-module --force
```

### Module Publish All

Publish assets for all modules:

```bash
php isekai module:publish-all
```

**Options:**

- `--force` - Force republish for all modules

## Utility Commands

### Cache Clear

Clear the application cache:

```bash
php isekai cache:clear
```

Clears all cached data from the default cache driver.

**Example output:**
```
✓ Cache cleared successfully.
```

### Route List

List all registered routes:

```bash
php isekai route:list
```

Displays all routes with their HTTP methods, URIs, and controller actions.

**Example output:**
```
Method   URI                    Action
GET      /                      HomeController@index
GET      /login                 AuthController@showLogin
POST     /login                 AuthController@login
...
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

