## Overview

The Log System is a set of tools for creating, managing, and saving log entries for the application. It helps developers track system events, debug errors, and record application activities in a structured and consistent manner.

###### The system includes:

- A base Logger class for handling log messages.
- A LoggerManager class to ensure a single instance of the logger.

## Base Logger Class

###### Namespace

`Streamline\Helpers`

###### Description

The `Logger` class is responsible for creating and storing logs in a structured format. It supports multiple log levels such as info, error, warning, and debug.

###### Class Properties

- protected string $logFile: The file where logs will be stored.

###### Constructor

```php
public function __construct(string $logFile)
```

- **Description**: Initializes the logger with a specified log file.
- **Parameters**:

  `string $logFile`: The file path for storing logs.

### Public Methods

###### log

```php
public function log(string $level, string $message, array $context = []): void
```

- Logs a message with a specified level.

- Parameters:

  `string $level`: The log level (info, error, etc.).
  `string $message`: The message to log.
  `array $context`: Data to interpolate into the message.

###### info

```php
public function info(string $message, array $context = []): void
```

- Logs an informational message.

###### error

```php
public function error(string $message, array $context = []): void
```

- Logs an error message.

###### warning

```php
public function warning(string $message, array $context = []): void
```

- Logs a warning message.

###### debug

```php
public function debug(string $message, array $context = []): void
```

- Logs a debug message.

### Private Methods

###### interpolate

```php
private function interpolate(string $message, array $context): string
```

- Replaces placeholders in the message with values from the context.

## LoggerManager Class

###### Namespace

`Streamline\Core`

###### Description

The LoggerManager class ensures that a single instance of the Logger is shared across the application using the Singleton pattern.

###### Class Properties

- `private static ?Logger $instance`: Stores the singleton instance of `Logger`.

### Public Methods

###### getLogger

```php
public static function getLogger(): Logger
```

- Provides a single instance of the `Logger`.
- Creates a new instance if none exists.
- Return: Instance of `\Streamline\Helpers\Logger`.

## Usage Examples

#### Logging a Message

```php
<?php

use Streamline\Helpers\Logger;

$logger = new Logger('/path/to/logs/app.log');
$logger->info('User {username} logged in.', ['username' => 'johndoe']);
$logger->error('An error occurred: {error}', ['error' => 'Database connection failed']);
```

#### Using LoggerManager

```php
<?php

use Streamline\Core\LoggerManager;

$logger = LoggerManager::getLogger();
$logger->debug('This is a debug message.');
```

## Log File Structure

The logs are stored in a human-readable format:

```log
[YYYY-MM-DD HH:MM:SS] LEVEL: Message
```

Example:

```log
[2024-12-08 15:00:00] INFO: User johndoe logged in.
[2024-12-08 15:05:00] ERROR: An error occurred: Database connection failed.
```

## Benefits

- **Ease of Debugging**: Structured logs simplify error tracking and resolution.
- **Centralized Management**: The `LoggerManager` ensures consistent use of a single logger instance.
- **Contextual Logging**: Supports message interpolation for detailed logs.

## Best Practices

- Always use `LoggerManager` to avoid multiple logger instances.
- Store logs in a secure, writable directory.
- Rotate or archive log files regularly to manage storage.