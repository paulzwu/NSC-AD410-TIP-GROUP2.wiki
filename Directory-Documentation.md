# App
## Controllers
* General notes about Controllers
    - All controllers must define their namespace i.e. 'namespace App\Controllers\Admin;'
    - All controllers must contain this line to be able to render views 'use \Core\View;'
    - All controllers should extend the base controller defined in the Core directory i.e. 'extends \Core\Controller'
        - Action functions (functions you intend to be a view) must be followed by the word Action (i.e. indexAction)
        - Could have multiple views defined in the same controller, which one gets called related to the route defined in index.php
### Admin
* Dashboard.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
* Editor.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
* FAQ.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
* Support.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
### Faculty
* Dashboard.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
* FAQ.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
* Support.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 
* TIP.php
    - function before()
        - Put any pre-render processing here (check for valid users, etc.)
    - indexAction()
        - Calls View::render and passes data to placeholders in view files 

## Models
* General notes about Models
    - This is where database access should occur
    - All Model classes must define their namespace as namespace 'App\Models;' or as a subdirectory if needed
    - To use PDO, you must include the 'use PDO;' line at the top of the file
    - All classes must extend '\Core\Model' from the Core directory
    - Functions defined can be called from the controllers to access the associative arrays returned from the database

*AdminDash.php
    - function getUser()
        - Should return user specs from Oauth to be used in page rendering
    - function getStats()
        - Should return the number of assessments complete, in-progress and not-started for the current academic year

## Views
### Admin
* dashboard.php
* datagrid.php
* faqs.php
* landing_dash.php
* navbar.php
* support.php
* tip_editor.php
### Faculty
* dashboard.php
* datagrid.php
* faqs.php
* landing_dash.php
* navbar.php
* support.php
* tip.php

# Core
* Router.php
* View.php
* Controller.php
* Config.php
* Model.php

# Public
* index.php
    - All routes for the app are defined in this file. Nothing else should go here.
    - The basic syntax is:      $router->add('{controller}/{action}')
        - Controller specifies which controller to route the request to
        - Action specifies which function will get called in the controller
        - Since we are using namespaces to distinguish between admin and faculty pages, to have the proper page called you must say which namespace should be used
        - In this example the word support is the name that should be used after the backslash in the URL to get to that page
            - $router->add('support', ['namespace' => 'Admin', 'controller' => 'Support', 'action' => 'index'])
## assets
### css
* datatables
* animate.css
* datatables.css
* styles.css
### js
* lib
* jquery-3.2.1.min.js
* justgage.js
* raphael-2.1.4.min.js
### img
*datatables
* alt_logo.png
# Logs
### Should log errors here

# Vendors
## 3rd Party Libraries