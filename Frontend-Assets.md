# Frontend Assets

IsekaiPHP uses Vite for modern frontend asset management and SCSS for stylesheet compilation.

## Overview

Vite provides:
- Fast development server with Hot Module Replacement (HMR)
- Optimized production builds
- SCSS compilation
- Modern JavaScript support

## Project Structure

Frontend assets are organized as follows:

```
resources/
├── js/
│   ├── app.js          # Main JavaScript entry point
│   └── scripts.js      # Additional scripts
└── scss/
    └── app.scss        # Main SCSS file
```

## Vite Configuration

Vite is configured in `vite.config.js`:

```1:22:vite.config.js
import { defineConfig } from 'vite';

export default defineConfig({
    build: {
        outDir: 'public/build',
        manifest: true,
        rollupOptions: {
            input: {
                app: 'resources/js/app.js',
            },
        },
    },
    },
    server: {
        host: '0.0.0.0',
        port: 5173,
        strictPort: true,
        hmr: {
            host: 'localhost',
        },
    },
});
```

**Configuration Options:**
- `outDir` - Output directory for built assets (`public/build`)
- `manifest` - Generate manifest file for asset mapping
- `input` - Entry points for your application
- `server` - Development server configuration

## Installing Dependencies

Install frontend dependencies:

```bash
npm install
```

This installs:
- Vite
- SCSS compiler
- Bootstrap
- Font Awesome
- jQuery
- DataTables
- Toastr
- And other dependencies

## Development Mode

Start the Vite development server:

```bash
npm run dev
```

This:
- Starts Vite dev server on port 5173
- Enables Hot Module Replacement (HMR)
- Watches for file changes
- Serves assets from the dev server

The development server automatically reloads when you change JavaScript or SCSS files.

## Production Build

Build assets for production:

```bash
npm run build
```

This:
- Compiles SCSS to CSS
- Bundles JavaScript
- Optimizes assets
- Generates manifest file
- Outputs to `public/build/`

## Using Assets in Views

### Vite Helper Function

The framework provides a `vite()` helper function to generate asset tags:

```88:121:src/Core/helpers.php
    function vite(string $entry = 'resources/js/app.js'): string
    {
        $manifestPath = base_path('public/build/.vite/manifest.json');
        $isProduction = file_exists($manifestPath);
        
        if ($isProduction) {
            // Production: use manifest
            $manifest = json_decode(file_get_contents($manifestPath), true);
            $html = '';
            
            if (isset($manifest[$entry])) {
                $asset = $manifest[$entry];
                
                // CSS files
                if (isset($asset['css'])) {
                    foreach ($asset['css'] as $css) {
                        $html .= '<link rel="stylesheet" href="/build/' . htmlspecialchars($css) . '">' . "\n    ";
                    }
                }
                
                // JS file
                if (isset($asset['file'])) {
                    $html .= '<script type="module" src="/build/' . htmlspecialchars($asset['file']) . '"></script>' . "\n    ";
                }
            }
            
            return $html;
        } else {
            // Development: use Vite dev server
            return '<script type="module" src="http://localhost:5173/@vite/client"></script>' . "\n    " .
                   '<script type="module" src="http://localhost:5173/' . htmlspecialchars($entry) . '"></script>' . "\n    ";
        }
    }
```

### In Blade Templates

Use the `vite()` helper in your layout:

```14:14:views/layouts/app.blade.php
    {!! vite() !!}
```

This automatically:
- Uses Vite dev server in development
- Uses compiled assets in production

**Development Output:**
```html
<script type="module" src="http://localhost:5173/@vite/client"></script>
<script type="module" src="http://localhost:5173/resources/js/app.js"></script>
```

**Production Output:**
```html
<link rel="stylesheet" href="/build/assets/app-abc123.css">
<script type="module" src="/build/assets/app-xyz789.js"></script>
```

### Asset URL Helper

Get asset URLs programmatically:

```66:81:src/Core/helpers.php
    function vite_asset(string $path): string
    {
        $manifestPath = base_path('public/build/.vite/manifest.json');
        
        // In development, return the Vite dev server URL
        if (file_exists($manifestPath)) {
            $manifest = json_decode(file_get_contents($manifestPath), true);
            if (isset($manifest[$path])) {
                return '/build/' . $manifest[$path]['file'];
            }
        }
        
        // Fallback for development or if manifest doesn't exist
        return 'http://localhost:5173/' . $path;
    }
```

Usage:

```php
$cssUrl = vite_asset('resources/js/app.js');
```

## SCSS Compilation

### Main SCSS File

The main SCSS file is `resources/scss/app.scss`:

```1:209:resources/scss/app.scss
// Import Bootstrap
@import 'bootstrap/scss/bootstrap';

// Import FontAwesome
@import '@fortawesome/fontawesome-free/scss/fontawesome';
@import '@fortawesome/fontawesome-free/scss/solid';
@import '@fortawesome/fontawesome-free/scss/regular';
@import '@fortawesome/fontawesome-free/scss/brands';

// Import DataTables
@import 'datatables.net-dt/css/jquery.dataTables.css';
@import 'datatables.net-responsive-dt/css/responsive.dataTables.css';

// Import Toastr
@import 'toastr/build/toastr.min.css';

// Custom variables
:root {
    --primary-color: #AF0F26;
    --primary-font: 'Roboto', sans-serif;
}

// Custom styles
* {
    font-size: 14px;
}
// ... more styles
```

### Importing Libraries

Import installed packages:

```scss
@import 'bootstrap/scss/bootstrap';
@import '@fortawesome/fontawesome-free/scss/fontawesome';
```

### Custom Styles

Add your custom styles:

```scss
// Custom variables
:root {
    --primary-color: #AF0F26;
    --primary-font: 'Roboto', sans-serif;
}

// Custom styles
.card {
    border: none;
    border-radius: 8px;
}
```

### SCSS Features

Use SCSS features like variables, nesting, mixins:

```scss
$primary-color: #AF0F26;

.btn-primary {
    background-color: $primary-color;
    
    &:hover {
        background-color: darken($primary-color, 10%);
    }
}
```

## JavaScript

### Entry Point

Main JavaScript entry point is `resources/js/app.js`:

```javascript
// Your JavaScript code here
```

### Importing Modules

Import installed packages:

```javascript
import 'bootstrap';
import '@fortawesome/fontawesome-free/js/all';
import 'jquery';
import 'datatables.net';
```

### Custom JavaScript

Add your custom JavaScript:

```javascript
document.addEventListener('DOMContentLoaded', function() {
    // Your code here
});
```

## Package.json Scripts

Available npm scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

**Commands:**
- `npm run dev` - Start development server
- `npm run build` - Build for production

## Production Deployment

### Build Assets

Before deploying to production:

```bash
npm run build
```

This generates optimized assets in `public/build/`.

### Environment Detection

The `vite()` helper automatically detects the environment:
- Checks for `public/build/.vite/manifest.json`
- If exists: uses production assets
- If not: uses development server

### Cache Busting

Vite automatically handles cache busting in production by appending hash to filenames:

```
app-abc123def456.css
app-xyz789ghi012.js
```

## Best Practices

### Keep Assets Organized

Organize assets by type:

```
resources/
├── js/
│   ├── app.js
│   ├── components/
│   └── utils/
└── scss/
    ├── app.scss
    ├── _variables.scss
    └── _components.scss
```

### Use SCSS Partials

Split SCSS into partials:

```scss
// app.scss
@import 'variables';
@import 'components';
@import 'layout';
```

### Optimize Images

Place images in `public/assets/images/` and reference them directly:

```html
<img src="/assets/images/logo.png" alt="Logo">
```

### Environment-Specific Configuration

Vite configuration can vary by environment using environment variables:

```javascript
export default defineConfig({
    // ... config
    server: {
        host: process.env.VITE_HOST || '0.0.0.0',
        port: process.env.VITE_PORT || 5173,
    },
});
```

---

Next: Learn about [CLI Commands](CLI-Commands) for framework utilities.

