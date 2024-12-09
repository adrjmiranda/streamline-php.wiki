## Overview

The Query Builder in Streamline is a robust solution for interacting with the database. It provides a structured and simplified way to perform CRUD (Create, Read, Update, Delete) operations and other common database queries. This system is built on top of the `Connection` and `Model` classes.

## Key Components

### 1. Database Connection (Connection Class)

The Connection class is responsible for establishing and managing the connection to the database using PDO. It ensures that the connection is a singleton instance to optimize performance and resource usage.

#### Key Features:

- Uses PDO for secure and efficient database interactions.
- Fetches database configurations from the `.env` file via the `DBConfig` class.
- Logs errors using the `Logger` class for troubleshooting.

#### Usage Example:

```php
use Streamline\Database\Connection;

// Get the PDO instance
$pdo = Connection::get();
```

### 2. Database Configuration (`DBConfig` Class)

The `DBConfig` class retrieves database connection settings from the `.env` file, ensuring flexibility and security.

#### Expected `.env` File Format:

```
DB_HOST=localhost
DB_PORT=3306
DB_NAME=your_database
DB_USER=root
DB_PASS=secret
DB_CHARSET=utf8mb4
```

#### Key Features:

- Reads environment variables for database configurations.
- Provides default PDO options (`ATTR_ERRMODE` and `ATTR_DEFAULT_FETCH_MODE`).

### 3. Base Model Class (Model Class)

The Model class provides a foundation for database entity models. It implements standard methods to interact with database tables.

#### Abstract Methods:

- `getTableName(): string`
- Defines the name of the database table for the model.

#### CRUD Methods:

- `find(int $id): ?object`
  Fetch a single row by ID.
- `all(): array`
  Fetch all rows.

- `create(array $data): int`
  Insert a new row and return its ID.

- `update(int $id, array $data): bool`
  Update a row by ID.

- `delete(int $id): bool`
  Delete a row by ID.

#### Other Features:

- `where(array $conditions): array`
  Fetch rows based on specific conditions.

- `paginate(int $limit, int $offset): array`
  Fetch rows with pagination.

- `count(): ?int`
  Get the total number of rows in a table.

- `query(string $sql, array $params = []): array`
  Execute custom SQL queries.

#### Usage Example:

```php
use Streamline\Core\Model;

class User extends Model
{
  protected function getTableName(): string
  {
    return 'users';
  }
}

$userModel = new User();
$users = $userModel->all();
```

## How to Use

1. Set Up the `.env` File: Place a `.env` file in the root directory of your project with the required database configurations.

2. Create a Model Class: Extend the `Model` class and implement the `getTableName` method.

```php
class Product extends Model
{
  protected function getTableName(): string
  {
    return 'products';
  }
}
```

3. Perform CRUD Operations: Use the methods provided by the `Model` class to interact with the database.

```php
$productModel = new Product();

// Create
$newProductId = $productModel->create([
  'name' => 'Laptop',
  'price' => 1200,
]);

// Read
$product = $productModel->find($newProductId);

// Update
$productModel->update($newProductId, ['price' => 1100]);

// Delete
$productModel->delete($newProductId);
```

## Error Handling

- Logs all database-related errors in logs/database.log.
- Ensures database exceptions are handled gracefully with custom error messages.

## Advanced Features

1. Transactions: Use beginTransaction, commit, and rollback methods for transactional operations.

2. Custom Queries: Use the query method for executing raw SQL queries.

```php
$customData = $productModel->query("SELECT \* FROM products WHERE price > :price", ['price' => 1000]);
```

This Query Builder setup ensures an efficient, secure, and developer-friendly way to interact with the database in the Streamline framework.