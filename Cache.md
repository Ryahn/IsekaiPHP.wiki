# Cache

IsekaiPHP provides a flexible caching system with multiple drivers for storing temporary data.

## Overview

The cache system supports multiple drivers:
- **File** - Stores cache in files
- **Array** - In-memory cache (per request)
- **Redis** - Redis-based caching

## Configuration

Cache configuration is in `config/cache.php`:

```php
return [
    'default' => env('CACHE_DRIVER', 'file'),
    
    'stores' => [
        'file' => [
            'driver' => 'file',
            'path' => storage_path('cache'),
            'ttl' => 3600,
        ],
        
        'array' => [
            'driver' => 'array',
        ],
        
        'redis' => [
            'driver' => 'redis',
            'host' => env('REDIS_HOST', '127.0.0.1'),
            'port' => env('REDIS_PORT', 6379),
            'password' => env('REDIS_PASSWORD', null),
            'database' => env('REDIS_DATABASE', 0),
            'timeout' => 0,
        ],
    ],
];
```

Set the default driver in `.env`:

```env
CACHE_DRIVER=file
```

## Basic Usage

### Using the Helper Function

```php
// Get from cache
$value = cache()->get('key');
$value = cache()->get('key', 'default');

// Store in cache
cache()->put('key', 'value');
cache()->put('key', 'value', 3600); // TTL in seconds

// Check if exists
if (cache()->has('key')) {
    // ...
}

// Delete from cache
cache()->forget('key');

// Clear all cache
cache()->flush();
```

### Using CacheManager

```php
use IsekaiPHP\Cache\CacheManager;

$cache = $app->getCacheManager();

$value = $cache->get('key', 'default');
$cache->put('key', 'value', 3600);
$cache->forget('key');
```

### Using Specific Driver

```php
// Use specific cache driver
$redisCache = cache()->driver('redis');
$redisCache->put('key', 'value');
```

## Cache Methods

### Get

```php
// Get value or default
$value = cache()->get('key', 'default');

// Get with callback (cache miss callback)
$value = cache()->remember('key', 3600, function() {
    return expensiveOperation();
});
```

### Put

```php
// Store value
cache()->put('key', 'value');
cache()->put('key', 'value', 3600); // With TTL in seconds
```

### Remember

```php
// Get or store
$value = cache()->remember('user:1', 3600, function() {
    return User::find(1);
});
```

### Forever

```php
// Store without expiration
cache()->forever('key', 'value');
```

### Has

```php
// Check if key exists
if (cache()->has('key')) {
    // ...
}
```

### Forget

```php
// Delete key
cache()->forget('key');
```

### Flush

```php
// Clear all cache
cache()->flush();
```

## Cache Drivers

### File Driver

Stores cache as files in the storage directory.

**Configuration:**

```php
'file' => [
    'driver' => 'file',
    'path' => storage_path('cache'),
    'ttl' => 3600, // Default TTL in seconds
],
```

### Array Driver

In-memory cache that only lasts for the current request. Useful for testing.

**Configuration:**

```php
'array' => [
    'driver' => 'array',
],
```

### Redis Driver

Redis-based caching. Requires Redis server.

**Configuration:**

```php
'redis' => [
    'driver' => 'redis',
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'port' => env('REDIS_PORT', 6379),
    'password' => env('REDIS_PASSWORD', null),
    'database' => env('REDIS_DATABASE', 0),
    'timeout' => 0,
],
```

**Environment Variables:**

```env
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DATABASE=0
```

## Custom Cache Drivers

Modules can register custom cache drivers. See [Modules](Modules) for details.

## Cache Tags (Future)

Cache tagging is not yet implemented but planned for future versions.

## Cache Clearing

### Via CLI

Clear cache using CLI:

```bash
php isekai cache:clear
```

### Programmatically

```php
cache()->flush();
```

## Best Practices

### Cache Expensive Operations

```php
$users = cache()->remember('users:active', 3600, function() {
    return User::where('active', true)->get();
});
```

### Cache Database Queries

```php
$post = cache()->remember("post:{$id}", 3600, function() use ($id) {
    return Post::find($id);
});
```

### Cache Configuration

```php
$config = cache()->remember('app:config', 86400, function() {
    return Config::all();
});
```

### Use Appropriate TTL

- Short TTL (seconds/minutes): Frequently changing data
- Medium TTL (hours): Moderately changing data
- Long TTL (days): Rarely changing data
- Forever: Static data

### Cache Keys

Use descriptive, namespaced keys:

```php
// Good
cache()->put('user:1:profile', $profile);
cache()->put('post:5:comments', $comments);

// Less ideal
cache()->put('data', $value);
cache()->put('info', $info);
```

---

Next: Learn about [Events](Events) for event-driven programming.

