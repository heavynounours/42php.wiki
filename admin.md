Administration panel
====================

The admin panel for **42php** is, by default, accessible at the `/admin` path. 
You can eventually change it in the routes file: `/config/routes.json`

It comes with default panels, for managing users, blog posts and static pages.

To add a panel, just add entries into the `AdminController@addMethods` method.

Add a automated panel
---------------------

**42php** comes with an automated admin panel, you just have to tell him the 
table name, the fields and their types, and everything is auto-managed.

```php
<?php

// Here the gestion for users. We define the unique name as "users", for the table "User".
$this->methods['users'] = new AdminTable([
    'mode' => 'auto',
    'hidden' => false, // Set true if you want to not add this panel to the navigation
    'table' => 'User', // Table name
    'title' => _t('Utilisateurs'), // Title of the panel (used in the panel, and in the navigation)
    'item' => _t('un utilisateur'), // Title of a single item
    'icon' => 'fi-torsos-all', // Icon of the nav, directly added in <i> class
    'fields' => [
        'genre' => [
            'type' => ['select', [
                'M.',
                'Mme.'
            ]],
            'title' => _t("Civilité")
        ],
        'firstname' => [
            'type' => 'text',
            'title' => _t("Prénom")
        ],
        'lastname' => [
            'type' => 'text',
            'title' => _t("Nom")
        ],
        'email' => [
            'type' => 'email',
            'unique' => true,
            'title' => _t("Adresse e-mail")
        ],
        'password' => [
            'type' => 'password',
            'title' => _t("Mot de passe")
        ],
        'photo' => [
            'type' => ['image', '256x256'],
            'title' => 'Photo de profil'
        ],
        'registered' => [
            'type' => 'datetime',
            'default' => date('Y-m-d H:i:s'),
            'title' => _t("Date d'inscription")
        ],
        'admin' => [
            'type' => 'bool',
            'default' => false,
            'title' => _t("Administrateur")
        ],
        'slug' => [
            'type' => 'text',
            'unique' => true,
            'title' => _t("Référence"),
            'ifEmpty' => function() {
                $base = Text::slug($_POST['firstname']).'-'.Text::slug($_POST['lastname']);
                $suffix = '';
                $res = true;
                while ($res) {
                    $res = Db::getInstance()->User->findOne([
                        'slug' => $base . $suffix
                    ]);
                    if ($res)
                        $suffix = $suffix == '' ? 1 : intval($suffix) + 1;
                }
                return $base . $suffix;
            }
        ],
        'lang' => [
            'type' => ['select', i18n::$__acceptedLanguages],
            'title' => _t("Langue")
        ]
    ],
    'header' => 'photo|email|admin' // the fields for the columns, into the list view
]);

?>
```

Each field has a similary structure :
* **type**: the type of the field. You can pass a single string, or, if you need to put a parameter, you can pass an array: `['fieldType', 'param']`
* **title**: the title of the field.
* **default**: default value for this field.
* **unique**: a boolean. If this field must be unique, **42php** will automatically check if the user set value exists in the table.
* **ifEmpty**: if the user set value is an empty string, the value will be set by the returned value of this anonymous function.


Field types
-----------

There is a list of all types actually supported by **42php** :

Type | Description | Parameters
--- | --- | ---
text | A text input. | -
html | A HTML source. Directly implements a WYSIWYG editor. | -
int | An integer. | -
float | A float variable. | -
price | A price. Automatically formats it for display, and replaces `,` to `.` for when saving. | -
password | Set a new password, with blowfish hash (7 rounds) if the password is not empty and equals to the confirm password value. | -
image | An image upload field. If you don't select any picture, the field isn't changed. | If you want to resize it, put as parameter : "width x height", without spaces. Ex: "640x480"
file | A file upload field. Sames rules than `image` type. | -
email | An email input. Validates email. If the email isn't valid, it doesn't change. | -
date | A date input. Directly implements date picker. | -
datetime | A datetime input. Directly implements date and time picker. | -
bool | A checkbox, sets `1` or `0` in database. | -
select | A select input. | The parameter is an array with values. If non-associative, the option value field is filled with the same string as the displayed value.
hidden | A hidden input, used with `default` field to fill it. | -


Add a custom panel
------------------

You can also create a custom panel, handled by an anonymous function :

```php
<?php

$this->methods['dashboard'] = new AdminTable([
    'mode' => 'standalone',
    'title' => _t('Tableau de bord'),
    'icon' => 'fi-home',
    'handler' => function() {
        return View::partial('admin/dashboard');
    }
]);

?>
```