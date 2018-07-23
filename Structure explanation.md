# Structure explanation

## /controllers

* Here is based controllers for main functional elements.
* Controller name using as part of API route.
* Controller has all required node modules.

## /core
#### /routes

* Here is based routes for different HTTP request.
* This part is static and don't need to be modified without special requirements.

#### app.js

* Main file with initialization for Express server.
* Here is connected main libraries for server security like Helmet.

#### db.js

* This is core functionality for work with DB.
* This file is static, but you can add new functionality for easy work in future.

#### router.js

* Main route file which connect required route based on HTTP request and send needed information.
* This file is static, but you can add here your custom routes.

## /modules

### 1.0

> This is API version number sliced to "main.seccond" type

#### users
 * This is folder which requires from same named controller on request.

##### POST_authenticate.js

* This is a route module which must do only one functionality part like Authentication.
* Prefix POST here only to detect file for right route type. For example Authentication function can be called only from POST request, and here is no way to call it from GET or PUT.
* Modules can connect required node_modules, but if many of server modules in one controller uses same node_modules - better to connect this node_module in controller.
