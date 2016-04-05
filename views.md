Views
=====

Views are PHP files which are simply executed in a buffer context. The params who
are given to the view are accessible directly by a variable, which has the same 
name.

Views are located in the `/views` directory. You can store views in subdirectories.

`testView.php`
```php
<?php

echo View::render('subdir/index', [
    'myVar' => [1, 2, 3, 4, 5]
]);

?>
```

`/views/subdir/index.php`
```php
<div class="row">
    <div class="small-12 column">
        List of the content of myVar : 
        <ul>
            <?php foreach ($myVar as $nb) { ?>
                <li><?= $nb ?></li>
            <?php } ?>
        </ul>
    </div>
</div>
```

The `View::render` method will auto-generate a full HTML5 template, and will put
your view between `<body>` and `</body>` tags.

If you just want to render your view, use `View::partial` with same parameters.