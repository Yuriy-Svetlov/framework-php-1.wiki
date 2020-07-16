
# Requests

```
$req = App::$request;
```

## GET
``` php
$model->user = $req::getParamGET('user');
```


## POST
``` php
$model->user = $req::getParamPOST('user');
```


## PUT
``` php
$model->user = $req::getParamPUT('user');
```


## JSON
``` php
$json = $req::getJSON();
$model->user = $req::getParamJSON($json, 'user');
```