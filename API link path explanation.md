# API link path explanation

>**Example link**
> ```http://server.com/API/apiVersion/controllerName/moduleName```

Where:

| Definition | Description |
| ------------- | ------------- |
| server.com | Server domain named |
| API | to call functionality only from API part |
| apiVersion | API version. Sliced from ```/server.js``` - ```CURRENT_API``` variable|
| controllerName | controller name from folder ```app/controllers/``` |
| moduleName | module name from ```app/modules/api_version/controllerName/``` |
