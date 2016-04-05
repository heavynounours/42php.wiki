Mailing
=======

Obviously, you can send HTML emails with **42php**. It's really the same use as the `mail` function, but it can send mails through many mail systems like Mailjet, Mandrill, etc ... 

You just have to call the `Mail::send` method : 

```php
<?php

Mail::send($to, $from, $subject, $htmlMessage);

?>
```

The `Mail::send` method will automatically add the plain text version, optimize your email body, and send it by the best way possible.

Providers
---------

You can choose the order of providers with the `Mail::$senders` attribute. `Mail::send` will call the first one, and if he returns `false`, `Mail::send` will call the second one, etc ...

You can add a provider by adding a public static method to the `Mail` class, adding the name of the method to the `Mail::$senders` array. If the mail is sent, return `true`, or `false` if an error occured.