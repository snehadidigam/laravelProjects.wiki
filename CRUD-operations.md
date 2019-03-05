**TOOLS**: PHP, WAP Server, Laravel Framework, MySQL Workbench.
**SCREENSHOTS**: 

### ADDING A SHARE
![](https://github.com/snehadidigam/laravelProjects/blob/master/CRUD%20OPERATIONS/screenshots/createshares.PNG)

### LIST OF SHARES
![](https://github.com/snehadidigam/laravelProjects/blob/master/CRUD%20OPERATIONS/screenshots/viewshares.PNG)

### EDITING A SHARE
![](https://github.com/snehadidigam/laravelProjects/blob/master/CRUD%20OPERATIONS/screenshots/editshares.PNG)

## **STEPS**:

**INSTALL LARAVEL AND CREATE PROJECT**

* `composer create-project --prefer-dist laravel/laravel myfirstapp` //creates project
* `cd myfirstapp` //go to the project folder
* `php artisan serve` //Laravel development server started: <http://127.0.0.1:8000>

**CONFIGURE MYSQL DATABASE**

Create a new schema in MySql WorkBench,
`Connection Name: LocalDatabase`
`Connection Method: Standard (TCP/IP)`
`HostName: localhost`
`Port: 3306`
`Username: root`
`Password: `

Edit `.env` file and update MYSQL configuration values:
`DB_CONNECTION=mysql`
`DB_HOST=127.0.0.1`
`DB_PORT=3306`
`DB_DATABASE=localdb`
`DB_USERNAME=root`
`DB_PASSWORD=`

**CREATE A MIGRATION AND MODEL**

* `php artisan make:model Share -m` // This will create a model Share.php in app folder and a create_shares_table.php in database\migrations folder

add column values in Share.php. 
* `php artisan migrate` //migration performed
* `php artisan migrate:rollback` //migrations changes undone
* `php artisan migrate:status` //list of migrations with status migrated:Y/N


**CREATE ROUTES AND CONTROLLER**

* `php artisan route:list` //To check the list of routes in our application
* `php artisan make:controller ShareController --resource` //creates a controller
* add `Route::resource('shares', 'ShareController');` in `web.php` to register all our routes in the application.
* create one file inside the views folder called `layout.blade.php` and use in other views.
* create a folder `shares` in the views folder and add views to create, edit and view shares: `create.blade.php`, `edit.blade.php`, `index.blade.php`

 

