# Storage

IsekaiPHP provides a flexible file storage system with support for local and cloud storage.

## Overview

The storage system supports multiple drivers:
- **Local** - Stores files on the local filesystem
- **S3** - Amazon S3 cloud storage

Modules can register additional storage drivers.

## Configuration

Storage configuration is in `config/storage.php`:

```php
return [
    'default' => env('STORAGE_DISK', 'local'),
    
    'disks' => [
        'local' => [
            'driver' => 'local',
            'root' => __DIR__ . '/../storage/app',
            'url' => '/storage',
        ],
        
        'public' => [
            'driver' => 'local',
            'root' => __DIR__ . '/../storage/app/public',
            'url' => '/storage/public',
        ],
        
        's3' => [
            'driver' => 's3',
            'key' => env('AWS_ACCESS_KEY_ID'),
            'secret' => env('AWS_SECRET_ACCESS_KEY'),
            'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
            'bucket' => env('AWS_BUCKET'),
            'url' => env('AWS_URL'),
        ],
    ],
];
```

Set the default disk in `.env`:

```env
STORAGE_DISK=local
```

## Basic Usage

### Using the Helper Function

```php
// Store file
storage()->put('path/to/file.txt', 'File contents');

// Get file contents
$contents = storage()->get('path/to/file.txt');

// Check if file exists
if (storage()->exists('path/to/file.txt')) {
    // ...
}

// Delete file
storage()->delete('path/to/file.txt');

// Get file URL
$url = storage()->url('path/to/file.txt');

// Copy file
storage()->copy('old/path.txt', 'new/path.txt');

// Move file
storage()->move('old/path.txt', 'new/path.txt');
```

### Using StorageManager

```php
use IsekaiPHP\Storage\StorageManager;

$storage = $app->getStorageManager();
$storage->put('file.txt', 'Contents');
```

### Using Specific Disk

```php
// Use specific disk
$s3Storage = storage()->disk('s3');
$s3Storage->put('file.txt', 'Contents');

// Or use default
storage()->disk('local')->put('file.txt', 'Contents');
```

## Storage Methods

### Put

```php
storage()->put(string $path, $contents): bool
```

Store file contents. Contents can be a string or file resource.

### Get

```php
storage()->get(string $path): ?string
```

Get file contents as string. Returns `null` if file doesn't exist.

### Exists

```php
storage()->exists(string $path): bool
```

Check if file exists.

### Delete

```php
storage()->delete(string $path): bool
```

Delete a file.

### Copy

```php
storage()->copy(string $from, string $to): bool
```

Copy a file.

### Move

```php
storage()->move(string $from, string $to): bool
```

Move/rename a file.

### Url

```php
storage()->url(string $path): string
```

Get public URL for a file.

### Size

```php
storage()->size(string $path): int
```

Get file size in bytes.

### Last Modified

```php
storage()->lastModified(string $path): int
```

Get file last modified timestamp.

### Files

```php
storage()->files(?string $directory = null): array
```

Get all files in a directory.

### Directories

```php
storage()->directories(?string $directory = null): array
```

Get all directories.

### Make Directory

```php
storage()->makeDirectory(string $path): bool
```

Create a directory.

### Delete Directory

```php
storage()->deleteDirectory(string $path): bool
```

Delete a directory and its contents.

## Storage Drivers

### Local Driver

Stores files on the local filesystem.

**Configuration:**

```php
'local' => [
    'driver' => 'local',
    'root' => __DIR__ . '/../storage/app',
    'url' => '/storage',
],
```

**Example:**

```php
// Store file
storage()->disk('local')->put('uploads/document.pdf', $fileContents);

// Get file
$contents = storage()->disk('local')->get('uploads/document.pdf');

// Get URL
$url = storage()->disk('local')->url('uploads/document.pdf');
// Returns: /storage/uploads/document.pdf
```

### Public Disk

A local disk for public files:

```php
'public' => [
    'driver' => 'local',
    'root' => __DIR__ . '/../storage/app/public',
    'url' => '/storage/public',
],
```

Create a symbolic link from `public/storage` to `storage/app/public`:

```bash
ln -s storage/app/public public/storage
```

### S3 Driver

Stores files on Amazon S3.

**Configuration:**

```php
's3' => [
    'driver' => 's3',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'bucket' => env('AWS_BUCKET'),
    'url' => env('AWS_URL'),
],
```

**Environment Variables:**

```env
STORAGE_DISK=s3
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-bucket-name
AWS_URL=https://your-bucket.s3.amazonaws.com
```

**Example:**

```php
// Store file on S3
storage()->disk('s3')->put('uploads/image.jpg', $imageData);

// Get file from S3
$contents = storage()->disk('s3')->get('uploads/image.jpg');

// Get S3 URL
$url = storage()->disk('s3')->url('uploads/image.jpg');
```

## Examples

### File Upload

```php
// In controller
public function upload(Request $request)
{
    $file = $request->file('image');
    $path = 'uploads/' . uniqid() . '.' . $file->getExtension();
    
    storage()->disk('public')->put($path, file_get_contents($file->getPathname()));
    
    $url = storage()->disk('public')->url($path);
    
    return response()->json(['url' => $url]);
}
```

### Store Generated Content

```php
// Generate and store PDF
$pdfContent = generatePdf($data);
storage()->put('reports/report-' . date('Y-m-d') . '.pdf', $pdfContent);
```

### Download File

```php
// Get file and send as download
$contents = storage()->get('exports/data.csv');
return response($contents)->header('Content-Type', 'text/csv')
                          ->header('Content-Disposition', 'attachment; filename="data.csv"');
```

### Check File Before Delete

```php
if (storage()->exists('temp/file.txt')) {
    storage()->delete('temp/file.txt');
}
```

### List Files

```php
// Get all files in directory
$files = storage()->files('uploads');

// Get all files recursively
function getAllFiles($directory) {
    $files = storage()->files($directory);
    $directories = storage()->directories($directory);
    
    foreach ($directories as $dir) {
        $files = array_merge($files, getAllFiles($dir));
    }
    
    return $files;
}
```

### Move Uploaded File

```php
// Move from temporary location to permanent
storage()->move('temp/upload-' . time() . '.jpg', 'images/final.jpg');
```

## Custom Storage Drivers

Modules can register custom storage drivers. See [Modules](Modules) for details.

```json
{
    "extensions": {
        "storage_drivers": {
            "azure": "YourModule\\Storage\\AzureDriver"
        }
    }
}
```

The driver class should implement `StorageInterface`:

```php
namespace YourModule\Storage;

use IsekaiPHP\Storage\StorageInterface;

class AzureDriver implements StorageInterface
{
    public function put(string $path, $contents): bool
    {
        // Azure Blob Storage implementation
        return true;
    }
    
    // Implement other methods...
}
```

## Best Practices

### Use Appropriate Disk

- **Private files:** Use `local` disk
- **Public files:** Use `public` disk (with symlink)
- **Large files/scale:** Use `s3` or cloud storage

### Organize File Paths

Use meaningful directory structures:

```php
// Good
storage()->put('uploads/users/123/avatar.jpg', $image);
storage()->put('exports/reports/2024/january.csv', $csv);

// Less ideal
storage()->put('file1.jpg', $image);
storage()->put('file2.csv', $csv);
```

### Validate Before Storing

```php
$file = $request->file('upload');

// Validate
if (!$file->isValid()) {
    return response()->json(['error' => 'Invalid file'], 400);
}

// Check size
if ($file->getSize() > 5000000) { // 5MB
    return response()->json(['error' => 'File too large'], 400);
}

// Store
storage()->put('uploads/' . $file->getClientOriginalName(), file_get_contents($file->getPathname()));
```

### Clean Up Temporary Files

```php
// Delete temporary files after processing
storage()->delete('temp/processed-' . $id . '.tmp');
```

### Use Unique Filenames

```php
// Generate unique filename
$filename = uniqid() . '-' . time() . '.' . $extension;
storage()->put('uploads/' . $filename, $contents);
```

---

Next: Learn about [Logging](Logging) for application logging.

