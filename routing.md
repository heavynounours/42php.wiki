Routing
=======

To create a route in **42php**, you just have to append an object to 
`/config/routes.json`

```json
"login": {
    "controller": "AuthController@login",
    "routes": {
        "fr": "/connexion/{mandatory-param}/{optional-param}?",
        "en": "/login/{mandatory-param}/{optional-param}?"
    }
}
```

The `controller` variable indicate which controller and method call: `ControllerName@MethodName`.

There is a route for each language implemented on the website. If you don't set
the route for a specific language, this page will never be reachable in this
language.

You can specify parameters by setting a special tag between braces: `{paramName}`.
If you want the last param to be optional, add an interrogation mark at the end: `{optionalParam}?`.

If you want to match an infinite number of parameters behind your route, just 
add a star (`*`) at the end: `/api/v1/*`.

The name of the route object is useful to generate an url into the current language :

```php
<?php

$url = Argv::createUrl('login', [
    'mandatory-param' => 'aValue',
    'optional-param' => ''
]);

?>
```