Database
========

The database connection is managed by PDO, and accessible via `Db` object. You
can write your own SQL queries, or use the MongoDB like syntax :

```php
<?php

// Get a single item
// SQL
$user = Db::get('SELECT id, email FROM User WHERE id=' . Db::quote($_GET['id']));
// MongoDB like
$user = Db::getInstance()->User->findOne(['id' => $_GET['id']], ['id', 'email']);
echo $user->id . ': ' . $user->email;


// Get a list of items
// SQL
$users = Db::query('SELECT id, email FROM User WHERE enabled = 1 AND (id IN (1, 2, 3) OR id = 42) ORDER BY id DESC, email ASC LIMIT 1, 10');
// MongoDB like
$users = Db::getInstance()->User->find([
    'enabled' => 1,
    'id' => [
        '$or' => [
            '$in' => [1, 2, 3],
            '$eq' => 42
        ]
    ]
], ['id', 'email'], ['id' => -1, 'email' => 1], '1, 10');
foreach ($users as $user)
    echo $user->id . ': ' . $user->email . '<br />';


// Update
// SQL
Db::exec('UPDATE User SET enabled = 0 WHERE id = 10');
// MongoDB like
Db::getInstance()->User->update(['id' => 10], ['enabled' => 0]);


// Delete
// SQL
Db::exec('DELETE FROM User WHERE id = 42');
// MongoDB like
Db::getInstance()->User->remove(['id' => 42]);


// Insert
// SQL
Db::exec('INSERT INTO User (email, enabled) VALUES ("test@test.com", 1)');
$id = Db::lastId();
// MongoDB like
$id = Db::getInstance()->User->insert([
    'email' => 'test@test.com',
    'enabled' => 1
]);


// Save : only for MongoDB Like : if id field is in data, updates, or insert
$id = Db::getInstance()->User->save([
    'email' => 'test@test.com',
    'enabled' => 1
]);

?>
```