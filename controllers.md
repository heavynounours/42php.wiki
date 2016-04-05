Controllers
===========

To create a controller, just create a class into the `/controllers` directory, 
which extends `Controller` class.

```php
<?php

class                       TestController extends Controller {
    public function         foo($p) {
        return 'My bar is ' . $p->status;
    }
}

echo Controller::run('TestController@foo', [
    'status' => 'opened'
]);
// Prints: My bar is opened

?>
```

Your methods can accept a single parameter, which is an object of all the 
parameters found in the route, or manually passed to `Controller::run`.
