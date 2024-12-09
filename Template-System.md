# Template System

## Overview

Stremaline's template system offers a powerful template redesign tool with variable substitution, custom function injection, session definition, inclusion of separate template parts and environment customization.

## Getting Started

### Basic Setup

To use the template system make sure you have created a folder containing your templates with the extension `.php` and define their path to the template system. Additionally you can define the path of a file that contains an array return key value pair containing custom functions that you can create to add to the templates (See an example in the Function File section). Observe the example:

```php
<?php

namespace App\Controllers;

use App\Models\UserModel;
use Streamline\Routing\Request;
use Streamline\Routing\Response;

use Streamline\Core\Template\Environment;

class HomeController extends Controller
{
  public function index(Request $request, Response $response, array $args = []): Response
  {
    $userModel = new UserModel();
    $users = $userModel->query("SELECT id, name, email FROM users");

    // Defining environment and creating instance
    $template = Environment::init('/app/views' . '/app/helpers/custom_template_functions.php');

    // Returning content from the rendered view
    $view = $template->render('home', [
      'pageTitle' => 'All Users',
      'users' => $users
    ]);

    $response->setBody($view);

    return $response;
  }
}
```

When passing the template name argument to the `render` function, if it contains the folder path to the file, it must not be separated by slashes `/`, but by periods `.`. See the example where the 'home.php' template is found inside the 'site' folder:

```php
$view = $template->render('site.home', []);
```

## Function File

The system allows you to define custom functions in a PHP file to be used in templates.

Example:

```php
<?php

use Streamline\Routing\Route;
use Streamline\Routing\UriParser;

$baseUrl = function (): string {
  $protocol = isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on' ? 'https' : 'http';
  $host = $_SERVER['HTTP_HOST'];

  return "{$protocol}://{$host}";
};

$toUri = function (string $alias): string {
  return UriParser::getUriFromRouteAlias($alias);
};

return [
  'baseUrl' => $baseUrl,
  'toUri' => $toUri
];
```

## Classe Template

The `Template` class is responsible for managing the template system. Below are the main features and methods available:

Properties

- `$viewsPath`: Base path to views files.
- `$masterTemplate`: Name of the main template that will be extended.
- `$masterData`: Data passed to the main template.
- `$templateContent`: Template content currently being processed.
- `$customFunctions`: Custom functions available in templates.
- `$sections`: List of sections defined in templates.
- `$currentSection`: Name of the section currently being processed.
- `$logger`: Logger instance for recording errors.

## Methods

- `\_\_construct(string $viewsPath)`
  Initializes the class with the base path for views and configures the logger.

- `addFunctions(array $functions)`
  Adds custom functions to the template.

- `render(string $template, array $data = [])`
  Renders the content of a template and returns it.

- `extends(string $masterTemplate, array $masterData = [])`
  Defines a main template to be extended.

- `block(): string`
  Returns the rendered content of the current template within the main template.

- `include(string $partialsName): string`
  Includes template snippets in another template.

- `escape(string $content, int $flags = ENT_QUOTES, $encoding = 'UTF-8')`
  Escapes special characters to avoid security issues.

- `section(string $name) and section()`
  Starts and ends a section in the template.

- `section(string $name, string $default = '')`
  Returns the content of a section or a default value if it is not defined.

## Environment Class

The `Environment` class is used to initialize the template environment. It carries the base path of the views and an optional list of custom functions.

## Main Method

- `init(string $viewsPath, ?string $functionsFilePath = null): Template`
  Initializes an instance of the `Template` class, loading custom functions from a PHP file, if provided.

## Extending from a Main Template

To extend from a parent template that must contain the output of the `block` function. Observe the example:

```php
<?php

<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta http-equiv="X-UA-Compatible" content="ie=edge" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title><?= $this->escape($pageTitle) ?></title>
	</head>
	<body>
		<?= $this->block() ?>
	</body>
</html>
```

The template that will extend from this parent template must contain the `extends` function where it will say the name of the parent template and pass the list of variables if necessary. Example:

```php
<?php $this->extends('master', ['pageTitle' => 'Home Page']); ?>

<h1>Home</h1>
```

## Adding Template Parts

Using the `include` function you can include parts of other external templates within another template. As in the example:

```php
<?php

<!DOCTYPE html>
<html lang="en">
	<head>
		<meta charset="UTF-8" />
		<meta http-equiv="X-UA-Compatible" content="ie=edge" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title><?= $this->escape($pageTitle) ?></title>
	</head>
	<body>
    <!-- Include navbar -->
    <?= $this->include('partials.navbar') ?>

		<?= $this->block() ?>

    <!-- Include footer -->
    <?= $this->include('partials.footer') ?>
	</body>
</html>
```

## Adding Sessions

You can also add code blocks that will be passed to the parent template in a personalized way in each template. These blocks are called sections. Example:

In the master template:

```php
<?php

<!DOCTYPE html>
<html lang="en">
	<head>
		<!-- ... -->

		<!-- Define section -->

    <?= $this->section('css_home') ?>
	</head>
  <body>

		<!-- ... -->
	</body>
</html>
```

In the template that extends from the master template:

```php
<?php $this->extends('master', ['pageTitle' => 'Home Page']); ?>

<?php $this->ssection('css_home'); ?>
  <link rel="stylesheet" href="/assets/css/styles.css">
<?php $this->esection(); ?>

<h1>Home</h1>
```

## Using Custom Functions Within the Template

To use a custom function within the template, you must call it through the `$call` object following the correct syntax. Example:

```php
<?php $this->extends('master', ['pageTitle' => 'Home Page']); ?>

<a href="<?= ($call->toUri)('home_page') ?>"></a>

<h1>Home</h1>
```

## Conclusion

The Streamline Template System is designed to provide flexibility, reusability, and a structured approach to template management. With features like variable substitution, custom function injection, template inheritance, and support for partials and sections, it simplifies the creation of dynamic and maintainable views. Whether building simple pages or complex layouts, this system empowers developers to focus on delivering high-quality user interfaces with minimal effort.