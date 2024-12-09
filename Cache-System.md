## Overview

The Cache System in Streamline provides a simple yet powerful mechanism for caching data to optimize application performance. By leveraging file-based caching, it reduces redundant processing and enhances response times for frequently accessed data.

This system integrates seamlessly with middleware, enabling developers to implement caching at the routing level, which is especially useful for web applications with dynamic content.

## Key Features

- **File-Based Storage**: Cache data is stored as files in a designated directory.
- **Time-to-Live (TTL)**: Cached items automatically expire after a configurable duration.
- **Simple API**: Includes methods for setting, retrieving, and managing cache entries.
- **Middleware Support**: Easily integrates with middlewares to automate request-response caching.

## Cache Class

The `Cache` class is the core of the system, providing methods to interact with the cache storage.

## Instantiating the Cache

When creating an instance of `Cache`, you must specify the directory for storing cache files. The directory will be created automatically if it doesn't exist.

```php
<?php

use Streamline\Core\Cache;

$cache = new Cache('/path/to/cache/directory');
```

## Available Methods

#### `set(string $key, mixed $value, int $ttl = 3600): void`

Stores a value in the cache with a specified TTL (default: 1 hour).

##### Parameters:

- `string $key`: A unique identifier for the cache entry.
- `mixed $value`: The value to store in the cache.
- `int $ttl`: Time-to-live in seconds.

Example:

```php
$cache->set('homepage', '<html>...</html>', 3600);
```

#### `get(string $key): mixed`

Retrieves a value from the cache by its key. If the entry doesn't exist or has expired, null is returned.

##### Parameters:

- `string $key`: The cache key to retrieve.

##### Returns:

- `mixed`: The cached value or `null` if not found.

Example:

```php
$content = $cache->get('homepage');
if ($content) {
    echo $content;
}
```

#### `delete(string $key): void`

Removes a specific entry from the cache.

##### Parameters:

- `string $key`: The key of the cache entry to delete.

Example:

```php
$cache->delete('homepage');
```

#### `clear(): void`

Clears all cache entries in the cache directory.

Example:

```php
$cache->clear();
```

## Middleware Integration

The `Cache` class can be integrated into middleware for efficient request-response caching. The following examples demonstrate its usage in middleware to serve and store cached responses.

### CacheMiddleware

Serves cached content if available, bypassing further request processing.

```php
<?php

namespace App\Middlewares;

use Streamline\Core\Cache;
use Streamline\Routing\Request;
use Streamline\Routing\Response;

class CacheMiddleware
{
  public function handle(Request $request, callable $next): mixed
  {
    $cache = new Cache('/path/to/cache');
    $cacheKey = md5($request->getUri());

    $cacheContent = $cache->get($cacheKey);

    if ($cacheContent !== null) {
      $response = new Response();
      $response->setBody($cacheContent)->send();
    }

    return $next($request);
  }
}
```

### StoreCacheMiddleware

Stores the response body in the cache after processing the request.

```php
<?php

namespace App\Middlewares;

use Streamline\Core\Cache;
use Streamline\Routing\Request;
use Streamline\Routing\Response;

class StoreCacheMiddleware
{
  public function handle(Request $request, callable $next): mixed
  {
    $response = $next($request);

    if ($response instanceof Response) {
      $cache = new Cache('/path/to/cache');
      $cacheKey = md5($request->getUri());

      $cache->set($cacheKey, $response->getBody(), 600); // Cache for 10 minutes
    }

    return $response;
  }
}
```

### Usage Example

Below is an example demonstrating the integration of caching middlewares in a web application:

```php
$router->get('/', HomeController::class . ':index')
        ->addMiddleware(CacheMiddleware::class)
        ->addMiddleware(StoreCacheMiddleware::class)
        ->alias('home_page');
```

## Best Practices

- **Set an Appropriate** TTL: Use a TTL that balances data freshness and cache efficiency.
- **Use Unique Keys**: Ensure cache keys are unique for each entry to prevent collisions.
- **Clear Unused Cache**: Periodically clear unused cache entries to free up disk space.
- **Combine with Middleware**: Leverage caching middleware to automate response caching and improve performance.

## Conclusion

The Cache System is a vital tool for optimizing performance in applications, reducing load times, and minimizing redundant processing. Its flexible API and integration with middleware make it a robust solution for dynamic and high-traffic web applications.