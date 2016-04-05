Session
=======

**42php** didn't use the PHP session system. In replacement, it stores the 
session data into MySQL, and can share the session between the website and a 
mobile application, for example.

The `Session` object have the same methods than the `Conf` object, and add the
`Session::save` method to save the session in the database, and the 
`Session::destroy` method to destroy the session.