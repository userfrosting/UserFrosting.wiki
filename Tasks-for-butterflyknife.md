## API pages
* Make sure all API pages sanitize input using `class_validator.php`
* Test security when directly calling API pages

## Permissions management
* Page for permits (adds and removes authorization for various functions in secure_functions.php, enumerate all possible secure functions with api/load_secure_functions.php.  Modify permissions for users, groups, and control page access (replace the Site Pages page))
* Accordion to organize permissions for groups and users

## Group management
* Separate page for group management (edit group names, home pages, etc, add users to a group from the group page, edit permits for groups)
* Root user can change groups `is_default` and `can_delete` values, set default primary group

## Installer
* Prompt user at install for config parameters

## Documentation! 
* Document frontend pages
* Document API pages
* Document secure functions
* Document db functions
* Document templating system
