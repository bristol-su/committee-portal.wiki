The following steps explain how to refactor a module produced using nWidart's Laravel Modules (running the command `php artisan module:make ModuleName`

* Remove package.json
* Edit webpack
* Create a Module Configuration
* Edit module.json - add in_development and dynamic_configuration
* Create two default named routes to direct to a user and admin page
* Create breadcrumbs for routes
* Create User, Admin and Layout view
* Change js and scss file names, and create a new vue instance in js
* Create an AuthServiceProvider and register it in the NGB Service Provider
* Register breadcrumbs file
* Implement logic for the main four module gates
* Create controller methods to show user and admin pages
* Create 6 permissions in libreoffice spreadsheet
* Check buttons, page loading, breadcrumbs, maintenance