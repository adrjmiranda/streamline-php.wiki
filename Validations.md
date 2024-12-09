## Overview

The Streamline Framework validation system provides a robust interface for applying validation rules to data received from HTTP requests. It consists of the `Validator` class, which manages validations, and the `Validations` trait, where pre-defined rules are implemented.

## Validator Class

The `Validator` class coordinates the validation process based on defined rules and uses the `Validations` trait to apply validations.

###### Namespace

`Streamline\Core`

###### Properties

- **`RULE_SEPARATOR`**: Validation rules separator (default: |).
- **`PARAMETER_SEPARATOR`**: Parameter separator in rules (default: :).
- **`$request`**: Instance of the `Request` class that contains the request data.
- **`$processedData`**: Stores the processed data after validation.

###### Construtor

```php
public function __construct(Request $request)
```

Receives an instance of the `Request` class to access the data sent in the request.

###### Métodos

```php
validations(array $rules): array
```

Performs validations based on the provided rules.

- Parameters:
    `array $rules`: Associative where the keys are the fields to be validated and the values ​​are the rules.

- Usage Example:

```php
<?php

$rules = [
'email' => 'required|email',
'password' => 'required|min:8|max:20',
];

$validator = new Validator($request);
$validatedData = $validator->validations($rules);
```

`methodAndParams(string $rule): array`

Extracts the method name and parameters of a rule.

- Parameters:
    `string $rule`: Validation rule (e.g.: min:8).

- Returns:
    Array with the method and parameters (e.g.: `['min', [8]]`).

## Trait Validations

The Validations trait implements the methods for predefined validations.

###### Namespace

`Streamline\Helpers`

###### Available Methods

```php
required(string $field, array $params): bool
```

Checks if the field is empty.

- Parameters:
    `string $field`: Field name.
    `array $params`: Not used.

```php
min(string $field, array $params): bool
```

Checks if the field has the minimum number of characters.

- Parameters:
    `string $field`: Field name.
    `array $params`: First element is the minimum number.

```php
max(string $field, array $params): bool
```

Checks if the field has the maximum number of characters.

- Parameters:
    `string $field`: Field name.
    `array $params`: First element is the maximum number.

```php
email(string $field, array $params): bool
```

Validates if the field contains a valid email.

- Parameters:
    `string $field`: Field name.
    `array $params`: Not used.

```php
unique(string $field, array $params): bool
```

Checks if the field value is unique in a database table.

- Parameters:
    `string $field`: Field name.
    `array $params`: First element is the table name.

```php
csrf(string $field, array $params): bool
```

Checks if the CSRF token sent in the request matches the token stored in the session.

- Parameters:
    `string $field`: Field name.
    `array $params`: Not used.

## Validation Flow

###### Define the Rules:

```php
$rules = [
'username' => 'required|min:3|max:20|unique:users',
'email' => 'required|email|unique:users',
'password' => 'required|min:8|max:20',
'_token' => 'csrf',
];
```

###### Instantiate the Validator:

```php
$validator = new Validator($request);
```

###### Perform the Validation:

```php
$validatedData = $validator->validations($rules);
```

- Handle Results:
- null: Invalid field.
- Processed value: Valid and sanitized field.

## Implementation Example

```php
try {
$rules = [
'email' => 'required|email|unique:users',
'password' => 'required|min:8',
];

$validator = new Validator($request);
$validatedData = $validator->validations($rules);

if ($validatedData) {
echo "Data validated successfully!";
}

} catch (Exception $e) {
echo "Error: " . $e->getMessage();
}
```

## Benefits

- **Flexibility**: Ability to easily add new validations.
- **Reusability**: Centralized and reusable validation methods.
- **Security**: Data sanitized and verified before being used.

With the validation system, the Streamline Framework provides a solid foundation to ensure that data is reliable and secure before any further processing.