## Overview

The Route System in the Streamline framework provides a powerful and flexible way to define, organize, and manage routes for your web application. It supports basic routing, route groups with middleware, and error handling. This page explains its core functionalities and demonstrates how to use the Router class effectively.

## Getting Started

### Basic Setup

To begin using the Route System, ensure the Streamline framework is installed and initialized in your project. Here's an example of setting up and defining basic routes:

```php
<?php

require_once __DIR__ . '/../vendor/autoload.php';

use Streamline\Bootstrap;
use Streamline\Core\Router;

// Application controller
use App\Controllers\HomeController;

// Application middleware
use App\Middlewares\CacheMiddleware;

// Initialize the framework
Bootstrap::initialize();

$router = new Router();

// Define a basic route
$router->get('/', HomeController::class . ':index')->addMiddleware(CacheMiddleware::class)->alias('home_page');

// Run the router
$router->run();
```

## Defining Routes

#### HTTP Methods

The Router class supports the following HTTP methods by default:

- GET
- POST
- PUT
- DELETE
- PATCH

You can define routes using these methods dynamically:

```php
$router->get('/about', HomeController::class . ':about');
$router->post('/submit', FormController::class . ':submit');
$router->put('/update', UpdateController::class . ':updateData');
```

Alternative way to add a route. Using array notation with two items: the controller and the method name:

```php
$router->get('/about', [HomeController::class , 'about']);
$router->post('/submit', [FormController::class , 'submit']);
$router->put('/update', [UpdateController::class , 'updateData']);
```

## Defining list of enabled HTTP methods

To define which HTTP methods will be enabled by default in your route system, you must use the `setCustomHttpMethods` function before adding any route. Example:

```php
$router = new Router();

// Defines list of enabled HTTP methods
$router->setCustomHttpMethods(['GET', 'POST', 'DELETE', 'PUT']);

$router->get('/about', [HomeController::class , 'about']);
$router->post('/submit', [FormController::class , 'submit']);

$router->run();
```

## Dynamic Parameters

Dynamic parameters in routes can be defined using square brackets []. For example:

```php
$router->get('/user/[id:%d]', UserController::class . ':show');
```

The definition of a parameter follows the following syntax: inside square brackets separated by a colon (:), first comes the name of the parameter and then the type of parameter. The parameter type can be preceded by (%) when mandatory or (?) when not mandatory.

#### Parameter types:

- ?d: only integers (not mandatory)
- %d: only integers (mandatory)
- ?t: only lowercase letters (a-z) or uppercase letters (A-Z) (not mandatory)
- %t: only lowercase letters (a-z) or uppercase letters (A-Z) (mandatory)
- ?dt: accepts lowercase letters, uppercase letters or integers (not mandatory)
- %dt: accepts lowercase letters, uppercase letters or integers (mandatory)

## Defining a Controller

To guarantee the correct functioning of the routes, the controller must be defined correctly as in the example:

```php
<?php

use Streamline\Routing\Request;
use Streamline\Routing\Response;

class HomeController {
  public function index(Request $request, Response $response, array $args = []): Response {
    return $response;
  }
}
```

The controller must have its public methods receiving an instance of `Request`, an instance of `Response` and a list of arguments and returning an instance of Response

## Middleware

Middleware can be added to individual routes or entire groups. Middleware classes must implement the required interface and are executed in the order they are defined.

Adding Middleware to a Route:

```php
$router->post('/protected', ProtectedController::class . ':handle')
       ->addMiddleware(AuthMiddleware::class)
       ->addMiddleware(TestMiddleware::class);
```

The middlewares will be executed in the order they were defined for the route.

## Defining a Middleware

To create middleware you must follow the pattern shown in the example:

```php
<?php

namespace App\Middlewares;

use Streamline\Routing\Request;

class HomeMiddleware
{
  public function handle(Request $request, callable $next)
  {
    // Middleware implementation
    // ...
    // ...

    return $next($request);
  }
}
```

The middleware must receive an instance of `Request` and a function, returning the function passing the `Request` instance as an argument.

## Alias of a Route (Route Name)

You can define aliases for each route. This alias must be unique for each route and in the case of dynamic routes, a second parameter must be passed, which is the list of route arguments: See the examples:

For a static route just pass the name:

```php
$router->get('/', HomeController::class . ':index')->addMiddleware(CacheMiddleware::class)->alias('home_page');
```

For a dynamic route, you must also pass the list of pre-defined arguments:

```php
$router->get('/user/[id:%d]', HomeController::class . ':index')->addMiddleware(CacheMiddleware::class)->alias('user_by_id', ['id' => 2]);
```

## Route Groups

Route groups allow you to define a common prefix for routes and apply middleware collectively. Example:

```php
$router->group('/add', function (Router $router): void {
  $router->post('/users/[name:%t]', TestController::class . ':store')->addMiddleware(TestMiddleware::class);
  $router->get('/users', TestController::class . ':store')->addMiddleware(TestMiddleware::class)->alias('all_users');
}, [FirstMiddleware::class, SecondMiddleware::class, ThirdMiddleware::class]);
```

## Setting Default Content According to HTTP Code

To define a default content for an error during the execution of the route system, such as a 404 error page, you can use the `setErrorContent` function as in the example:

```php
$router->setErrorContent(404, ErrorController::class . ':notFound');
$router->setErrorContent(500, ErrorController::class . ':serverError');
```

The function receives the error code, then the controlling class followed by the method.

## Running the Router

The run method processes the incoming request and sends the appropriate response:

```php
$router->run();
```

Make sure this is the last step in your route setup to ensure all routes and middleware are processed correctly.

## Advanced Example

Here’s a complete example demonstrating various features:

```php
<?php

require_once __DIR__ . '/../vendor/autoload.php';

use Streamline\Bootstrap;
use Streamline\Core\Router;

// Application controller
use App\Controllers\HomeController;
use App\Controllers\TestController;

// Application middleware
use App\Middlewares\TestMiddleware;
use App\Middlewares\AuthMiddleware;

// Initialize the framework
Bootstrap::initialize();

$router = new Router();

// Basic routes
$router->get('/', HomeController::class . ':index')->alias('home_page');

// Grouped routes with middleware
$router->group('/admin', function (Router $router): void {
    $router->post('/posts/[id]', TestController::class . ':store')->addMiddleware(TestMiddleware::class);
    $router->delete('/posts/[id]', TestController::class . ':delete');
}, [AuthMiddleware::class]);

// Error handling
$router->setErrorContent(404, ErrorController::class . ':notFound');

// Run the router
$router->run();
```

## Conclusion

The Router class in the Streamline framework is a powerful tool for managing routes and middleware in your application. By leveraging groups, dynamic parameters, and error handling, you can build scalable and maintainable web applications effortlessly.