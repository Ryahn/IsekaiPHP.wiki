# Configuration

IsekaiPHP uses configuration files and environment variables to manage application settings.

## Configuration Files

Configuration files are stored in the `config/` directory:

```
config/
├── app.php          # Application settings
├── database.php     # Database settings
├── cache.php        # Cache configuration
├── logging.php      # Logging configuration
├── mail.php         # Mail configuration
├── modules.php      # Module system configuration
├── session.php      # Session configuration
└── storage.php      # Storage configuration
```

## Application Configuration

Application settings are in `config/app.php`:

```1:12:config/app.php
<?php

return [
    'name' => env('APP_NAME', 'IsekaiPHP'),
    'env' => env('APP_ENV', 'local'),
    'debug' => env('APP_DEBUG', false),
    'url' => env('APP_URL', 'http://localhost'),
    'timezone' => 'UTC',
    'locale' => 'en',
    'fallback_locale' => 'en',
    'key' => env('APP_KEY', ''),
];
```

### Available Settings

- **name** - Application name
- **env** - Environment (local, production, etc.)
- **debug** - Enable/disable debug mode
- **url** - Application URL
- **timezone** - Default timezone
- **locale** - Default locale
- **fallback_locale** - Fallback locale
- **key** - Application encryption key

## Database Configuration

Database settings are in `config/database.php`:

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

### Connection Settings

- **default** - Default connection name
- **connections** - Available database connections
  - **driver** - Database driver (mysql, pgsql, etc.)
  - **host** - Database host
  - **port** - Database port
  - **database** - Database name
  - **username** - Database username
  - **password** - Database password
  - **charset** - Character set
  - **collation** - Collation
  - **prefix** - Table prefix
  - **strict** - Enable strict mode
  - **engine** - Storage engine

## Environment Variables

Configuration values use the `env()` helper to read from environment variables. The `.env` file stores these values.

### .env File

Create a `.env` file in the project root:

```env
APP_NAME=IsekaiPHP
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost
APP_KEY=

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### Environment Variable Syntax

```php
env('KEY', 'default')
```

- First parameter: environment variable name
- Second parameter: default value if not set

### Generate Application Key

Generate a secure application key:

```bash
php isekai key:generate
```

This automatically updates `APP_KEY` in your `.env` file.

## Accessing Configuration

### Using Config Class

Access configuration values:

```php
use IsekaiPHP\Core\Config;

// Get config value
$appName = Config::get('app.name');

// Get with default
$value = Config::get('app.name', 'Default');

// Get nested value
$dbHost = Config::get('database.connections.mysql.host');
```

### Configuration Loading

Configuration is loaded during application bootstrap:

```21:33:src/Core/Config.php
        // Load .env file
        if (file_exists($basePath . '/.env')) {
            $dotenv = \Dotenv\Dotenv::createImmutable($basePath);
            $dotenv->load();
        }

        // Load config files
        $configPath = $basePath . '/config';
        if (is_dir($configPath)) {
            $files = glob($configPath . '/*.php');
            foreach ($files as $file) {
                $key = basename($file, '.php');
                self::$config[$key] = require $file;
```

The Config class:
1. Loads `.env` file
2. Loads all PHP files from `config/` directory
3. Stores them in memory

## Environment Detection

Check the current environment:

```php
$env = Config::get('app.env');

if ($env === 'production') {
    // Production-specific code
}
```

Common environments:
- **local** - Local development
- **staging** - Staging server
- **production** - Production server

## Debug Mode

Enable/disable debug mode via `APP_DEBUG`:

```env
APP_DEBUG=true   # Development
APP_DEBUG=false  # Production
```

Debug mode affects:
- Error display
- Exception handling
- Logging verbosity

**Important:** Always set `APP_DEBUG=false` in production!

## Creating Custom Configuration

### Add Configuration File

Create a new config file, e.g., `config/mail.php`:

```php
<?php

return [
    'driver' => env('MAIL_DRIVER', 'smtp'),
    'host' => env('MAIL_HOST', 'smtp.mailtrap.io'),
    'port' => env('MAIL_PORT', 2525),
    'username' => env('MAIL_USERNAME'),
    'password' => env('MAIL_PASSWORD'),
];
```

Access it:

```php
$mailHost = Config::get('mail.host');
```

### Environment Variables

Add corresponding environment variables to `.env`:

```env
MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
```

## Cache Configuration

Cache settings are in `config/cache.php`. See [Cache](Cache) documentation.

## Logging Configuration

Logging settings are in `config/logging.php`. See [Logging](Logging) documentation.

## Mail Configuration

Mail settings are in `config/mail.php`. See [Mail](Mail) documentation.

## Modules Configuration

Module system settings are in `config/modules.php`:

```php
return [
    'route_prefix' => 'modules',
    'disabled' => [],
    'auto_install_dependencies' => true,
];
```

**Options:**
- **route_prefix** - Prefix for module routes (default: `modules`)
- **disabled** - Array of disabled module names
- **auto_install_dependencies** - Automatically install module dependencies (default: `true`)

See [Modules](Modules) documentation.

## Session Configuration

Session settings are in `config/session.php`. See [Session](Session) documentation.

## Storage Configuration

Storage settings are in `config/storage.php`. See [Storage](Storage) documentation.

## Configuration Caching

Currently, configuration is loaded on every request. For production optimization, you may want to cache configuration.

## Best Practices

### Use Environment Variables

Store sensitive data in `.env`, not in config files:

```php
// Good
'password' => env('DB_PASSWORD'),

// Bad
'password' => 'mysecretpassword',
```

### Provide Defaults

Always provide default values:

```php
'host' => env('DB_HOST', '127.0.0.1'),
```

### Don't Commit .env

Add `.env` to `.gitignore`:

```gitignore
.env
.env.backup
```

### Use .env.example

Create a `.env.example` file with placeholder values:

```env
APP_NAME=IsekaiPHP
APP_KEY=
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### Environment-Specific Configs

Use different `.env` files for different environments:

- `.env.local` - Local development
- `.env.staging` - Staging
- `.env.production` - Production

Load them based on environment:

```bash
# In production
cp .env.production .env
```

### Validate Configuration

Validate critical configuration on application start:

```php
if (empty(Config::get('app.key'))) {
    throw new Exception('APP_KEY is required');
}
```

## Security Considerations

### Protect .env File

Ensure `.env` is not publicly accessible. The file should be outside the web root or protected by server configuration.

### Use Strong Keys

Generate strong application keys:

```bash
php isekai key:generate
```

### Never Commit Secrets

Never commit `.env` files or hardcode secrets in configuration files.

---

Next: See [API Reference](API-Reference) for detailed class documentation.

