Models
======

The models in **42php** aren't the MVC models, but more auto-managed objects. 
It represents a single item of the database.

```php
<?php

class                           User extends Model {
    public                      $email;
    public                      $password;
    public                      $firstname;
    public                      $lastname;
    public                      $genre;
    public                      $registered;
    public                      $admin = false;
    public                      $slug;
    public                      $lang;
    public                      $photo;
    
    /*
    ** This method is automatically called before saving the object
    */
    public function             beforeSave() {
        if ($this->slug == '') {
            $base = Text::slug($this->firstname).'-'.Text::slug($this->lastname);
            $suffix = '';
            $res = true;
            while ($res) {
                $res = Db::getInstance()->User->findOne([
                    'slug' => $base . $suffix
                ]);
                if ($res)
                    $suffix = $suffix == '' ? 1 : intval($suffix) + 1;
            }
            $this->slug = $base . $suffix;
        }
    }

    public function             setPassword($newPassword) {
        $this->password = Hash::blowfish($newPassword);
        return $this;
    }

    public function             testPassword($password) {
        return Hash::same($password, $this->password);
    }
    
    /*
    ** Override of the Model::toJson method, returning data to export to API
    */
    public function             toJson($forSession = false) {
        $d = parent::toJson();
        unset($d['password']);
        if (!$forSession)
            unset($d['admin']);
        return $d;
    }
}

// Usage
$user = new User(); // New user
$user = new User(42); // Load the user id n°42

$user->email = 'test@test.com';
$user->setPassword('MyNewPassword');

$user->save();
$newUser = $user->duplicate();

$newUser->admin = true;
$newUser->save();
echo 'The new user ID is ' . $newUser->id;

$user->delete();

// Find all users who are not admin, to change the passwords
$users = User::find([
    'admin' => false
]);
foreach ($users as $user) {
    $user->setPassword( Text::random(8) );
    $user->save();
}

// Find one user
$user = User::findOne([
    'lastname' => 'Doe'
]);
if (!$user)
    echo "No user";
else
    var_dump($user->toJson());

?>
```