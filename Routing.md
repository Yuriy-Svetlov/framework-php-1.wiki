# Routing

### Destination
`/config/routing/`

### Types routing
* One Routing
* Group Routing

### One Routing

``` php
req($url, $controller, $action, $request_method, $reg_exp)
```

- `$url` (string|regexp) - URL or regular expression. If use regular expression need to set parameter `$reg_exp` to `true`.

- `$controller` (string) - Classlink to controller. As example: `"\app\controllers\IndexController"`

- `$action` (string) - Name of action function in controller. As example: `"index"`

- `$request_method` (false|array) [default is false] - default all request methods are allowed. Can be array of allow request methods, as example: `["GET", "POST", "PUT", "DELETE"]` and other.

- `$reg_exp` (boolean) [default is false] - if is`true` will use regular expression in `$url`. As example: `"/^\/upload\/post.*$/"`

