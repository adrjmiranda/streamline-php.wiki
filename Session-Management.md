## Overview

Streamline's Session Management provides a straightforward API for managing PHP sessions efficiently. It offers a range of methods for working with session data, including setting, retrieving, removing, and checking session items. Additionally, it includes utilities for clearing or destroying sessions, managing session IDs, and ensuring secure session handling.

## Getting Started

### Basic Setup

The SessionManager class is automatically designed to start a session if none exists. To begin managing session data, simply instantiate the class:

```php
<?php

use Streamline\Core\SessionManager;

$session = new SessionManager();
```

Once instantiated, you can leverage the provided methods to interact with session data.

## Available Methods

The `SessionManager` class includes several methods for handling session-related operations.

#### `set(string $key, mixed $value): void`

Sets a value in the session under the specified key.

##### Parameters:

- `string $key`: The key to store the value.
- `mixed $value`: The value to store.

Example:

```php
$session->set('user_id', 123);
```

#### `get(string $key, mixed $default = null): mixed`

Retrieves a value from the session. If the key does not exist, it ##### returns the provided default value.

##### Parameters:

- `string $key`: The key to retrieve.
- `mixed $default`: The value to return if the key does not exist (default: null).

Example:

```php
$userId = $session->get('user_id', 0);
```

#### `remove(string $key): void`

Removes a specific key-value pair from the session.

##### Parameters:

- `string $key`: The key to remove.

Example:

```php
$session->remove('user_id');
```

#### `has(string $key): bool`

Checks whether a specific key is defined in the session.

##### Parameters:

- `string $key`: The key to check.

##### Returns:

- `bool`: `true` if the key exists, `false` otherwise.

Example:

```php
if ($session->has('user_id')) {
    echo 'User is logged in.';
}
```

#### `clear(): void`

Removes all items from the session.

Example:

```php
$session->clear();
```

#### `destroy(): void`

Destroys the current session and clears all session data.

Example:

```php
$session->destroy();
```

#### `getId(): string`

Retrieves the current session ID.

##### Returns:

- `string`: The current session ID.

Example:

```php
$sessionId = $session->getId();
```

#### `regenerateId(bool $deleteOldSession = true): void`

Regenerates the session ID, optionally deleting the old session.

##### Parameters:

- `bool $deleteOldSession`: Whether to delete the old session data (default: true).

Example:

```php
$session->regenerateId();
```

## Usage Example

Below is an example demonstrating common session operations:

```php
<?php

use Streamline\Core\SessionManager;

$session = new SessionManager();

// Set a value in the session
$session->set('username', 'john_doe');

// Check if a session key exists
if ($session->has('username')) {
    echo 'Logged in as: ' . $session->get('username');
}

// Remove a specific session key
$session->remove('username');

// Regenerate the session ID for added security
$session->regenerateId();
```

## Conclusion

The SessionManager class simplifies session handling, ensuring a clean and secure approach to managing user data across requests. Its intuitive API supports robust session management, making it a valuable tool for any application that relies on PHP sessions.