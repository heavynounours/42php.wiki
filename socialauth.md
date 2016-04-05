Social login
============

To enable social login, you can set, in `/config/global.json`, `auth.social.facebook.enabled` and `auto.social.google.enabled` to `true`.

You have to create a website application in Facebook (https://developers.facebook.com/quickstarts/?platform=web), and set `app_id` and `app_secret` in the config file.

You also have to create a Google OAuth v2.0 client from the Google API Console (https://console.developers.google.com), and set `client_id` and `client_secret` in the config file.

To add a provider, add a method in the `SocialAuth` class.

Ex: We want to add Twitter as a provider : 

We define the provider slug to `twitter`.

`/core/SocialAuth.php`
```php
<?php

class                 SocialAuth {
    // ...

    private function  twitter() {
        // Do your process
        return [
               'email' => 'user@email.com',
               'provider' => 'twitter',
               'provider_id' => '123456789',
               'firstname' => 'John',
               'lastname' => 'Doe',
               'genre' => 'male', // Or "female"
               'email_verified' => true, // or false
               'photo' => ''
        ];
    }
}

?>
```

Then, you can add a link to log a user with it : 

`/socialauth?service=twitter&redirect=%2F`