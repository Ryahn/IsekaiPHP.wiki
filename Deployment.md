# Deployment

This guide covers deploying IsekaiPHP applications to production.

## Docker Deployment

IsekaiPHP includes Docker configuration for containerized deployment using Docker Compose.

### Docker Compose Setup

The `docker-compose.yml` file defines three services:

- **php** - PHP-FPM service
- **nginx** - Web server
- **db** - MySQL database

### Starting Services

Start all services:

```bash
docker-compose up -d
```

Stop services:

```bash
docker-compose down
```

View logs:

```bash
docker-compose logs -f
```

### Service Configuration

**PHP Service:**

```yaml
php:
  build:
    context: .
    dockerfile: docker/php/Dockerfile
  container_name: isekaiphp-php
  volumes:
    - .:/var/www/html
    - ./storage:/var/www/html/storage
  networks:
    - r7torrents-network
```

**Nginx Service:**

```yaml
nginx:
  image: nginx:alpine
  container_name: isekaiphp-nginx
  volumes:
    - .:/var/www/html
    - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
  ports:
    - "8282:80"
  depends_on:
    - php
```

**Database Service:**

```yaml
db:
  image: mysql:8.0
  container_name: isekaiphp-db
  environment:
    MYSQL_ROOT_PASSWORD: root
    MYSQL_DATABASE: torrent_db
    MYSQL_USER: torrent_user
    MYSQL_PASSWORD: torrent_pass
  volumes:
    - db_data:/var/lib/mysql
  ports:
    - "3406:3306"
```

## Production Checklist

### 1. Environment Configuration

Update `.env` for production:

```env
APP_NAME=YourAppName
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com
APP_KEY=<generated-key>

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=secure_password
```

**Important:**
- Set `APP_DEBUG=false`
- Use strong database passwords
- Generate secure `APP_KEY`
- Update `APP_URL` to your domain

### 2. Generate Application Key

```bash
php isekai key:generate
```

### 3. Build Frontend Assets

Build production assets:

```bash
npm run build
```

This creates optimized assets in `public/build/`.

### 4. Run Migrations

```bash
php isekai migrate
```

### 5. Set Permissions

Ensure proper file permissions:

```bash
chmod -R 775 storage
chmod -R 775 public/build
```

### 6. Configure Web Server

#### Nginx Configuration

Ensure `docker/nginx/default.conf` is properly configured:

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/html/public;
    
    index index.php index.html;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    location ~ \.php$ {
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

### 7. Security Considerations

#### Hide Sensitive Files

Ensure `.env` is not publicly accessible. The file should be outside `public/` directory.

#### Disable Directory Listing

In Nginx:

```nginx
location / {
    autoindex off;
}
```

#### HTTPS

Use HTTPS in production. Configure SSL certificates:

```nginx
server {
    listen 443 ssl;
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    # ... rest of config
}
```

#### CSRF Protection

Ensure CSRF middleware is enabled on all POST/PUT/DELETE routes.

#### Password Hashing

Always use `password_hash()` for passwords:

```php
$password = password_hash($password, PASSWORD_DEFAULT);
```

### 8. Database Backups

Set up regular database backups:

```bash
# Manual backup
docker exec isekaiphp-db mysqldump -u root -p database_name > backup.sql

# Restore
docker exec -i isekaiphp-db mysql -u root -p database_name < backup.sql
```

### 9. Logging

Configure error logging. Check PHP error logs:

```bash
docker-compose logs php
```

### 10. Performance Optimization

#### Enable OPcache

Ensure OPcache is enabled in PHP for better performance.

#### Use Production Builds

Always use `npm run build` for production, not `npm run dev`.

#### Database Indexing

Ensure proper database indexes are in place for frequently queried columns.

## Manual Deployment (Non-Docker)

### 1. Server Requirements

- PHP 8.1+
- MySQL 5.7+
- Web server (Nginx/Apache)
- Composer
- Node.js 18+ (for building assets)

### 2. Install Dependencies

```bash
composer install --no-dev --optimize-autoloader
npm install
npm run build
```

### 3. Configure Environment

Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
# Edit .env with production values
```

### 4. Set Permissions

```bash
chmod -R 775 storage
chmod -R 775 public/build
```

### 5. Configure Web Server

#### Apache Configuration

Ensure `public/` is the document root:

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    DocumentRoot /path/to/isekaiphp/public
    
    <Directory /path/to/isekaiphp/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

Enable mod_rewrite for clean URLs.

#### Nginx Configuration

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /path/to/isekaiphp/public;
    
    index index.php;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

### 6. Run Migrations

```bash
php isekai migrate
```

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.1'
      
      - name: Install dependencies
        run: composer install --no-dev
      
      - name: Build assets
        run: |
          npm install
          npm run build
      
      - name: Deploy
        run: |
          # Your deployment commands
```

## Monitoring

### Application Monitoring

Monitor application health:

- Check error logs regularly
- Monitor database performance
- Track response times
- Monitor disk usage

### Health Check Endpoint

Create a simple health check:

```php
// routes/web.php
$router->get('/health', function () {
    return Response::json(['status' => 'ok']);
});
```

## Troubleshooting

### Permission Issues

```bash
chmod -R 775 storage
chown -R www-data:www-data storage
```

### Database Connection Issues

- Verify database credentials in `.env`
- Check database server is running
- Ensure network connectivity (Docker)

### Asset Loading Issues

- Run `npm run build` to generate production assets
- Check `public/build/` directory exists
- Verify file permissions

### 500 Errors

- Check error logs
- Verify `APP_DEBUG=true` temporarily to see errors
- Check file permissions
- Verify PHP extensions are installed

---

For more information, see the main documentation or framework README.

