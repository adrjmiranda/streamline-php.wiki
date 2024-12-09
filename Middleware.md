## Overview

The middleware system in the Streamline Framework provides a powerful mechanism for intercepting and processing HTTP requests before they reach their intended destination (e.g., controller actions). This system allows you to apply reusable logic like authentication, logging, or error handling in a clean and organized manner.

## Middleware Queue

The `Queue` class is responsible for managing the execution of middleware in the framework. It processes middleware in the order they are added to a route and ensures each middleware interacts seamlessly with the next.

---

## Queue Class

### Namespace

`Streamline\Middlewares`

### Description

The `Queue` class manages middleware execution for each route. Middleware are executed sequentially in the order they are added, and once all middleware are processed, the controller action is executed.

### Properties

- **`$middlewares`**: An array of middleware classes to be executed.
- **`$route`**: The `Route` instance associated with the middleware queue.
- **`$request`**: An instance of the `Request` class containing request data.
- **`$response`**: An instance of the `Response` class used to configure the HTTP response.
- **`$args`**: Arguments to be passed to the controller action.

### Constructor

```php
public function __construct(
    Route $route,
    Request $request,
    Response $response,
    array $args,
    array $middlewares
)
```

The constructor initializes the middleware queue for the given route.

### Parameters

- **`Route $route`**: The route being processed.
- **`Request $request`**: The HTTP request instance.
- **`Response $response`**: The HTTP response instance.
- **`array $args`**: Arguments passed to the controller action.
- **`array $middlewares`**: List of middleware to be executed.

## Methods

`handle(): mixed`

Executes the middleware queue for the route.

- **Returns**: The result of the controller action or the final middleware in the queue.

Example:

```php
$runner = array_reduce(
    array_reverse($this->middlewares),
    function ($next, $middleware) {
        return function ($request) use ($next, $middleware): mixed {
            return (new $middleware())->handle($request, $next);
        };
    },
    function ($request) {
        return $this->route->executeControllerAction($this->request, $this->response, $this->args);
    }
);

return $runner($this->request);
```

## Adding Middleware to Routes

Middleware can be added to specific routes using the `addMiddleware` method. Middleware are processed in the order they are added to the route.

Example:

```php
$router->post('/protected', ProtectedController::class . ':handle')
       ->addMiddleware(AuthMiddleware::class)
       ->addMiddleware(TestMiddleware::class);
```

In the example above:

- `AuthMiddleware` will be executed first.
- `TestMiddleware` will be executed next.
- Finally, the `handle` method of `ProtectedController` will be called.

## Middleware Implementation

Middleware classes must implement a `handle` method, which receives the `Request` object and the `$next` callable.

### Example Middleware:

```php
namespace App\Middlewares;

use Streamline\Routing\Request;

class AuthMiddleware
{
    public function handle(Request $request, callable $next)
    {
        if (!$request->isAuthenticated()) {
            throw new \Exception('Unauthorized');
        }

        return $next($request);
    }
}
```

Explanation

- **Check Request**: The middleware checks if the request is authenticated.
- **Throw Exception**: If authentication fails, an exception is thrown.
- **Proceed**: If the request is authenticated, it calls the next middleware or the controller action.

## Benefits of the Middleware System

- **Modularity**: Logic is encapsulated in reusable middleware classes.
- **Flexibility**: Middleware can be easily added, removed, or reordered.
- **Separation of Concerns**: Keeps controllers focused on core business logic.

The middleware system in Streamline Framework simplifies request handling while maintaining clean and maintainable code.