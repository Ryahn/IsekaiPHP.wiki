# Events

IsekaiPHP includes an event system that implements the observer pattern, allowing you to decouple different parts of your application.

## Overview

The event system allows you to:
- Dispatch events from anywhere in your application
- Listen to events and perform actions
- Use wildcard patterns for event listening
- Subscribe multiple listeners to the same event

## Basic Usage

### Dispatching Events

Use the `event()` helper function:

```php
event('user.created', ['user' => $user]);
```

Or use the EventDispatcher directly:

```php
use IsekaiPHP\Events\EventDispatcher;

$events = $app->getEventDispatcher();
$events->dispatch('user.created', ['user' => $user]);
```

### Listening to Events

Register event listeners:

```php
use IsekaiPHP\Events\EventDispatcher;

$events = $app->getEventDispatcher();

$events->listen('user.created', function($payload, $event) {
    // Handle the event
    $user = $payload['user'];
    // Send welcome email, log, etc.
});
```

## Event Classes

### Creating Event Classes

Use the CLI to create event classes:

```bash
php isekai make:event UserCreated
```

This creates `src/Events/UserCreated.php`:

```php
<?php

namespace IsekaiPHP\Events;

class UserCreated extends Event
{
    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }
}
```

### Dispatching Event Classes

```php
use IsekaiPHP\Events\UserCreated;

event(new UserCreated($user));
```

Or:

```php
$events = $app->getEventDispatcher();
$events->dispatch(UserCreated::class, new UserCreated($user));
```

## Event Listeners

### Creating Listener Classes

Create listener using CLI:

```bash
php isekai make:listener SendWelcomeEmail
php isekai make:listener SendWelcomeEmail --event=UserCreated
```

This creates `src/Events/Listeners/SendWelcomeEmail.php`:

```php
<?php

namespace IsekaiPHP\Events\Listeners;

use IsekaiPHP\Events\UserCreated;

class SendWelcomeEmail
{
    public function handle($payload, $event)
    {
        if ($payload instanceof UserCreated) {
            $user = $payload->user;
            // Send welcome email
        }
    }
}
```

### Registering Listeners

#### Closure Listeners

```php
$events = $app->getEventDispatcher();

$events->listen('user.created', function($payload, $event) {
    $user = $payload->user;
    // Send email
});
```

#### Class Listeners

```php
use IsekaiPHP\Events\Listeners\SendWelcomeEmail;

$events->listen('user.created', SendWelcomeEmail::class);
```

#### Class@Method Listeners

```php
$events->listen('user.created', 'SendWelcomeEmail@handle');
```

### Event Subscribers

Create subscribers for multiple events:

```php
class UserEventSubscriber
{
    public function subscribe(EventDispatcher $events): void
    {
        $events->listen('user.created', [self::class, 'handleUserCreated']);
        $events->listen('user.updated', [self::class, 'handleUserUpdated']);
    }

    public function handleUserCreated($payload, $event)
    {
        // Handle user created
    }

    public function handleUserUpdated($payload, $event)
    {
        // Handle user updated
    }
}

// Register subscriber
$events->subscribe(UserEventSubscriber::class);
```

## Wildcard Listeners

Use wildcards to listen to multiple events:

```php
// Listen to all user events
$events->listen('user.*', function($payload, $event) {
    // Handle any user event
});

// Listen to all events
$events->listen('*', function($payload, $event) {
    // Log all events
});
```

Wildcard patterns:
- `*` - Matches any string
- `user.*` - Matches user.created, user.updated, etc.

## Examples

### User Registration Event

**Event:**

```php
// src/Events/UserCreated.php
<?php

namespace IsekaiPHP\Events;

class UserCreated extends Event
{
    public $user;

    public function __construct($user)
    {
        $this->user = $user;
    }
}
```

**Listeners:**

```php
// src/Events/Listeners/SendWelcomeEmail.php
<?php

namespace IsekaiPHP\Events\Listeners;

use IsekaiPHP\Events\UserCreated;
use IsekaiPHP\Mail\MailManager;

class SendWelcomeEmail
{
    public function handle($payload, $event)
    {
        if ($payload instanceof UserCreated) {
            $mail = mail();
            $mail->to($payload->user->email)
                 ->subject('Welcome!')
                 ->body('Welcome to our application!')
                 ->send();
        }
    }
}
```

**Register Listener:**

```php
// In Application bootstrap or service provider
$events = $app->getEventDispatcher();
$events->listen(UserCreated::class, SendWelcomeEmail::class);
```

**Dispatch Event:**

```php
use IsekaiPHP\Events\UserCreated;

$user = User::create([...]);
event(new UserCreated($user));
```

### Order Created Event

```php
// Dispatch event
event('order.created', [
    'order' => $order,
    'user' => $user,
]);

// Listen to event
$events->listen('order.created', function($payload, $event) {
    $order = $payload['order'];
    
    // Send confirmation email
    // Update inventory
    // Log transaction
});
```

## Event Dispatcher Methods

### Listen

```php
$events->listen(string $event, $listener): void
```

Register an event listener.

### Subscribe

```php
$events->subscribe($subscriber): void
```

Subscribe to multiple events via a subscriber class.

### Dispatch

```php
$events->dispatch(string $event, $payload = []): ?array
```

Dispatch an event and return listener responses.

### Forget

```php
$events->forget(string $event): void
```

Remove all listeners for an event.

### Flush

```php
$events->flush(): void
```

Remove all event listeners.

### Has Listeners

```php
if ($events->hasListeners('user.created')) {
    // Event has listeners
}
```

## Best Practices

### Use Event Classes for Complex Events

```php
// Good
event(new UserCreated($user));

// Less ideal for complex data
event('user.created', ['user' => $user, 'timestamp' => now(), ...]);
```

### Keep Listeners Focused

Each listener should do one thing:

```php
// Good - focused listener
class SendWelcomeEmail
{
    public function handle($payload, $event)
    {
        // Only send email
    }
}

// Less ideal - does too much
class HandleUserCreated
{
    public function handle($payload, $event)
    {
        // Send email
        // Update stats
        // Log activity
        // Send notification
    }
}
```

### Use Wildcards for Logging

```php
// Log all events
$events->listen('*', function($payload, $event) {
    logger()->info("Event fired: {$event}", $payload);
});
```

### Register Listeners in Service Providers

For better organization, register listeners in service providers:

```php
class AppServiceProvider implements ServiceProvider
{
    public function boot(Container $container): void
    {
        $events = $container->make(EventDispatcher::class);
        $events->listen(UserCreated::class, SendWelcomeEmail::class);
    }
}
```

---

Next: Learn about [Mail](Mail) for sending emails.

