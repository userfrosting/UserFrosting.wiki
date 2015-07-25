The lifecycle of the UserFrosting application extends the standard lifecycle of a Slim application.  Here is the breakdown:

1. PHP `session_start` is called (`config-userfrosting.php`)
2. The Slim application is instantiated (`config-userfrosting.php`)
3. Set database, path, and URL config information (`config-userfrosting.php`)
4. Set database table aliases (`initialize.php`)
5. Initialize database table columns and names (`initialize.php`)
6. Load site settings, either default or from the database (`initialize.php`)
7. Create page schema (`initialize.php`)
8. Set the current user as a guest user (`initialize.php`)
9. Setup the messaging environment based on user info (`initialize.php`)
10. Setup error handlers (`UserFrosting.php`)
11. **`slim.before` hook is called**
12. Set current user to logged in user, if one is available (`middleware/usersession/UserSession.php`)
13. Setup Twig global variables and functions based on user info (`initialize.php`)
14. Initialize plugins (`initialize.php`) 
