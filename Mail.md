# Mail

IsekaiPHP provides a flexible mail system with support for multiple mail drivers.

## Overview

The mail system supports multiple drivers:
- **SMTP** - Standard SMTP email sending
- **Mailgun** - Mailgun API integration
- **SendGrid** - SendGrid API integration

Modules can register additional mail drivers (e.g., Postmark).

## Configuration

Mail configuration is in `config/mail.php`:

```php
return [
    'default' => env('MAIL_DRIVER', 'smtp'),
    
    'drivers' => [
        'smtp' => [
            'driver' => 'smtp',
            'host' => env('MAIL_HOST', 'smtp.mailtrap.io'),
            'port' => env('MAIL_PORT', 2525),
            'from' => env('MAIL_FROM_ADDRESS', 'noreply@example.com'),
            'from_name' => env('MAIL_FROM_NAME', 'IsekaiPHP'),
        ],
        
        'mailgun' => [
            'driver' => 'mailgun',
            'domain' => env('MAILGUN_DOMAIN'),
            'secret' => env('MAILGUN_SECRET'),
            'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
        ],
        
        'sendgrid' => [
            'driver' => 'sendgrid',
            'api_key' => env('SENDGRID_API_KEY'),
        ],
    ],
];
```

Set the default driver in `.env`:

```env
MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_FROM_ADDRESS=noreply@example.com
MAIL_FROM_NAME=IsekaiPHP
```

## Basic Usage

### Using the Helper Function

```php
// Send simple email
mail()->send('user@example.com', 'Subject', 'Message body');

// Send email with options
mail()->send('user@example.com', 'Subject', 'Message body', [
    'from' => 'sender@example.com',
    'from_name' => 'Sender Name',
    'reply_to' => 'reply@example.com',
    'cc' => 'cc@example.com',
    'bcc' => 'bcc@example.com',
]);

// Send email using a view
mail()->sendView('user@example.com', 'Subject', 'emails.welcome', [
    'name' => 'John Doe',
]);
```

### Using MailManager

```php
use IsekaiPHP\Mail\MailManager;

$mail = $app->getMailManager();
$mail->send('user@example.com', 'Subject', 'Message body');
```

### Using Specific Driver

```php
// Use specific mail driver
$mailgun = mail()->driver('mailgun');
$mailgun->send('user@example.com', 'Subject', 'Message body');
```

## Sending Emails

### Simple Email

```php
mail()->send('user@example.com', 'Welcome!', 'Thank you for joining us!');
```

### Email with Options

```php
mail()->send('user@example.com', 'Order Confirmation', 'Your order has been confirmed.', [
    'from' => 'orders@example.com',
    'from_name' => 'Order System',
    'reply_to' => 'support@example.com',
    'cc' => 'manager@example.com',
]);
```

### Email with View

```php
// Create view: views/emails/welcome.blade.php
// {{ $name }}, welcome to our platform!

mail()->sendView('user@example.com', 'Welcome', 'emails.welcome', [
    'name' => 'John Doe',
]);
```

## Mail Drivers

### SMTP Driver

Uses PHP's built-in `mail()` function with SMTP configuration.

**Configuration:**

```php
'smtp' => [
    'driver' => 'smtp',
    'host' => env('MAIL_HOST', 'smtp.mailtrap.io'),
    'port' => env('MAIL_PORT', 2525),
    'from' => env('MAIL_FROM_ADDRESS', 'noreply@example.com'),
    'from_name' => env('MAIL_FROM_NAME', 'IsekaiPHP'),
],
```

**Environment Variables:**

```env
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_FROM_ADDRESS=noreply@example.com
MAIL_FROM_NAME=IsekaiPHP
```

### Mailgun Driver

Uses Mailgun API for sending emails.

**Configuration:**

```php
'mailgun' => [
    'driver' => 'mailgun',
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
],
```

**Environment Variables:**

```env
MAIL_DRIVER=mailgun
MAILGUN_DOMAIN=your-domain.com
MAILGUN_SECRET=your-api-key
MAILGUN_ENDPOINT=api.mailgun.net
```

### SendGrid Driver

Uses SendGrid API for sending emails.

**Configuration:**

```php
'sendgrid' => [
    'driver' => 'sendgrid',
    'api_key' => env('SENDGRID_API_KEY'),
],
```

**Environment Variables:**

```env
MAIL_DRIVER=sendgrid
SENDGRID_API_KEY=your-api-key
```

## Custom Mail Drivers

Modules can register custom mail drivers. See [Modules](Modules) for details.

### Example: Postmark Driver

A module can register a Postmark driver:

```json
{
    "extensions": {
        "mail_drivers": {
            "postmark": "YourModule\\Mail\\PostmarkDriver"
        }
    }
}
```

The driver class should implement `MailInterface`:

```php
namespace YourModule\Mail;

use IsekaiPHP\Mail\MailInterface;

class PostmarkDriver implements MailInterface
{
    public function send(string $to, string $subject, string $message, array $options = []): bool
    {
        // Postmark API implementation
        return true;
    }
}
```

## Examples

### Welcome Email

```php
use IsekaiPHP\Events\UserCreated;

$events->listen(UserCreated::class, function($payload, $event) {
    if ($payload instanceof UserCreated) {
        $user = $payload->user;
        
        mail()->sendView(
            $user->email,
            'Welcome to Our Platform!',
            'emails.welcome',
            ['name' => $user->name]
        );
    }
});
```

### Password Reset Email

```php
$resetToken = generateResetToken();

mail()->sendView(
    $user->email,
    'Reset Your Password',
    'emails.password-reset',
    [
        'name' => $user->name,
        'reset_url' => url("/reset-password?token={$resetToken}"),
    ]
);
```

### Order Confirmation Email

```php
mail()->send(
    $order->customer_email,
    'Order #' . $order->id . ' Confirmed',
    "Your order has been confirmed and will be shipped soon.",
    [
        'from' => 'orders@example.com',
        'from_name' => 'Order System',
        'reply_to' => 'support@example.com',
    ]
);
```

## Mail Manager Methods

### Send

```php
mail()->send(string $to, string $subject, string $message, array $options = []): bool
```

Send a simple email.

**Options:**
- `from` - Sender email address
- `from_name` - Sender name
- `reply_to` - Reply-to email address
- `cc` - CC email address(es)
- `bcc` - BCC email address(es)

### Send View

```php
mail()->sendView(string $to, string $subject, string $view, array $data = [], array $options = []): bool
```

Send an email using a Blade view template.

### Driver

```php
mail()->driver(?string $driver = null): MailInterface
```

Get a specific mail driver instance.

## Best Practices

### Use Views for HTML Emails

Use Blade views for formatted emails:

```php
mail()->sendView($email, $subject, 'emails.welcome', $data);
```

### Set Appropriate From Address

Always set a valid "from" address:

```php
mail()->send($email, $subject, $message, [
    'from' => 'noreply@example.com',
    'from_name' => 'Your App',
]);
```

### Handle Errors

```php
try {
    $sent = mail()->send($email, $subject, $message);
    if (!$sent) {
        logger()->error('Failed to send email', ['email' => $email]);
    }
} catch (\Exception $e) {
    logger()->error('Email sending error', ['error' => $e->getMessage()]);
}
```

### Queue Emails (Future)

Email queuing is planned for future versions to improve performance.

---

Next: Learn about [Session](Session) for session management.

