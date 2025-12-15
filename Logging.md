# Logging

IsekaiPHP provides a PSR-3 compatible logging system with support for multiple log channels.

## Overview

The logging system is PSR-3 compatible and supports multiple channels:
- **File** - Single log file
- **Daily** - Daily rotating log files
- **Syslog** - System logging

## Configuration

Logging configuration is in `config/logging.php`:

```php
return [
    'default' => env('LOG_CHANNEL', 'file'),
    
    'channels' => [
        'file' => [
            'driver' => 'file',
            'path' => __DIR__ . '/../storage/logs/isekaiphp.log',
            'permission' => 0644,
        ],
        
        'daily' => [
            'driver' => 'daily',
            'path' => __DIR__ . '/../storage/logs',
            'days' => env('LOG_DAYS', 7),
            'permission' => 0644,
        ],
        
        'syslog' => [
            'driver' => 'syslog',
            'ident' => 'isekaiphp',
            'facility' => LOG_USER,
        ],
    ],
];
```

Set the default channel in `.env`:

```env
LOG_CHANNEL=file
LOG_DAYS=7
```

## Basic Usage

### Using the Helper Function

```php
// Log with default channel
logger()->info('User logged in');
logger()->error('Database connection failed');
logger()->warning('Deprecated function used');

// Log with context
logger()->info('User logged in', ['user_id' => 123]);
logger()->error('Payment failed', ['order_id' => 456, 'amount' => 99.99]);

// Use specific channel
logger('daily')->info('Important event');
logger('syslog')->error('Critical error');
```

### Using Logger

```php
use IsekaiPHP\Log\Logger;

$logger = $app->getLogger();
$logger->info('Message');
$logger->error('Error message', ['context' => 'data']);
```

## Log Levels

PSR-3 log levels (from most to least severe):

1. **emergency** - System is unusable
2. **alert** - Action must be taken immediately
3. **critical** - Critical conditions
4. **error** - Error conditions
5. **warning** - Warning conditions
6. **notice** - Normal but significant condition
7. **info** - Informational messages
8. **debug** - Debug-level messages

### Usage Examples

```php
// Emergency
logger()->emergency('System is down!', ['server' => 'web1']);

// Alert
logger()->alert('Payment system unavailable');

// Critical
logger()->critical('Database connection lost');

// Error
logger()->error('Failed to process order', ['order_id' => 123]);

// Warning
logger()->warning('API rate limit approaching', ['limit' => 1000, 'used' => 950]);

// Notice
logger()->notice('User changed email', ['user_id' => 456]);

// Info
logger()->info('User logged in', ['user_id' => 789]);

// Debug
logger()->debug('Processing request', ['method' => 'POST', 'path' => '/api/users']);
```

## Log Channels

### File Channel

Single log file. All logs go to one file.

**Configuration:**

```php
'file' => [
    'driver' => 'file',
    'path' => __DIR__ . '/../storage/logs/isekaiphp.log',
    'permission' => 0644,
],
```

**Usage:**

```php
logger()->info('Message'); // Logs to isekaiphp.log
```

**Pros:**
- Simple
- Easy to find all logs

**Cons:**
- File can grow large
- Not rotated automatically

### Daily Channel

Daily rotating log files. Creates a new file each day.

**Configuration:**

```php
'daily' => [
    'driver' => 'daily',
    'path' => __DIR__ . '/../storage/logs',
    'days' => env('LOG_DAYS', 7), // Keep logs for 7 days
    'permission' => 0644,
],
```

**Usage:**

```php
logger('daily')->info('Message'); // Logs to isekaiphp-2024-01-15.log
```

**Pros:**
- Automatic rotation
- Easy to find logs by date
- Automatic cleanup of old logs

**Cons:**
- Multiple files to manage

**File Naming:**

Logs are stored as `isekaiphp-YYYY-MM-DD.log`.

### Syslog Channel

Uses system logging (syslog).

**Configuration:**

```php
'syslog' => [
    'driver' => 'syslog',
    'ident' => 'isekaiphp',
    'facility' => LOG_USER,
],
```

**Usage:**

```php
logger('syslog')->error('Critical error');
```

**Pros:**
- Centralized system logging
- Works with log aggregation tools

**Cons:**
- Requires system configuration
- Less portable

## Examples

### User Actions

```php
// Log user login
logger()->info('User logged in', [
    'user_id' => $user->id,
    'ip' => $request->ip(),
    'user_agent' => $request->header('User-Agent'),
]);

// Log user logout
logger()->info('User logged out', ['user_id' => $user->id]);
```

### Errors

```php
try {
    // Some operation
    processPayment($order);
} catch (\Exception $e) {
    logger()->error('Payment processing failed', [
        'order_id' => $order->id,
        'error' => $e->getMessage(),
        'trace' => $e->getTraceAsString(),
    ]);
}
```

### API Requests

```php
logger()->debug('API request', [
    'method' => $request->method(),
    'path' => $request->path(),
    'ip' => $request->ip(),
    'response_time' => $responseTime,
]);
```

### Performance Monitoring

```php
$start = microtime(true);
// ... operation ...
$duration = microtime(true) - $start;

if ($duration > 1.0) { // Log slow operations
    logger()->warning('Slow operation detected', [
        'operation' => 'database_query',
        'duration' => $duration,
    ]);
}
```

### Security Events

```php
// Log failed login attempts
logger()->warning('Failed login attempt', [
    'email' => $request->input('email'),
    'ip' => $request->ip(),
]);

// Log suspicious activity
logger()->alert('Suspicious activity detected', [
    'user_id' => $user->id,
    'action' => 'multiple_failed_attempts',
    'ip' => $request->ip(),
]);
```

### Database Operations

```php
// Log database queries (in development)
if (config('app.debug')) {
    logger()->debug('Database query', [
        'query' => $query,
        'bindings' => $bindings,
        'time' => $executionTime,
    ]);
}
```

## Context Data

Include relevant context data in logs:

```php
// Good - includes context
logger()->error('Payment failed', [
    'order_id' => 123,
    'user_id' => 456,
    'amount' => 99.99,
    'payment_method' => 'credit_card',
    'error_code' => 'INSUFFICIENT_FUNDS',
]);

// Less useful - minimal context
logger()->error('Payment failed');
```

## Channel Selection

Use different channels for different purposes:

```php
// Application logs
logger('file')->info('User action');

// Important events (daily rotation)
logger('daily')->info('Order completed', ['order_id' => 123]);

// System logs
logger('syslog')->error('Critical system error');
```

## Best Practices

### Use Appropriate Log Levels

```php
// Emergency - System is unusable
logger()->emergency('Database server crashed');

// Alert - Immediate action required
logger()->alert('Security breach detected');

// Critical - Critical error
logger()->critical('Payment gateway unavailable');

// Error - Error occurred
logger()->error('Failed to send email');

// Warning - Warning condition
logger()->warning('API rate limit exceeded');

// Info - Informational
logger()->info('User registered');

// Debug - Debug information
logger()->debug('Processing request data');
```

### Include Context

Always include relevant context:

```php
logger()->error('Operation failed', [
    'user_id' => $user->id,
    'operation' => 'payment',
    'details' => $details,
]);
```

### Don't Log Sensitive Data

Avoid logging passwords, credit card numbers, tokens, etc.:

```php
// Bad
logger()->info('User logged in', ['password' => $password]);

// Good
logger()->info('User logged in', ['user_id' => $user->id]);
```

### Use Daily Channel for Production

```php
// config/logging.php
'default' => env('LOG_CHANNEL', 'daily'),

// .env
LOG_CHANNEL=daily
LOG_DAYS=30  # Keep logs for 30 days
```

### Monitor Log File Sizes

Set up log rotation to prevent disk space issues:

```php
'daily' => [
    'driver' => 'daily',
    'days' => 7, // Auto-delete logs older than 7 days
],
```

---

Next: Learn about [Validation](Validation) for request validation.

