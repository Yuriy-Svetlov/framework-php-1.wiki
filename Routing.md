# Routing

Warging!

Single quotes ' are recommended, but not double "

### Destination
`/config/routing/`

_________

### Types routing
* One Routing
* Group Routing

_________

### One Routing

``` php
req($url, $controller, $action, $request_method, $reg_exp)
```

- `$url` (string|regexp) - URL or regular expression. If use regular expression need to set parameter `$reg_exp` to `true`. Example use regular expression: `"/^\/upload\/post.*$/"`

- `$controller` (string) - Classlink to controller. As example: `"\app\controllers\IndexController"`

- `$action` (string) - Name of action function in controller. As example: `"index"`

- `$request_method` (false|array) [default is false] - default all request methods are allowed. Can be array of allow request methods, as example: `['GET', 'POST', 'PUT', 'DELETE']` and other.

- `$reg_exp` (boolean) [default is false] - if is`true` will use regular expression in `$url`.


**Example**

``` php
<?php
namespace app\config\routing;
use approot\AppRouting;

class Routing extends AppRouting
{

    public function init(){

    	$this->req('/', '\app\controllers\IndexController', 'index', ['GET']);
        $this->req('/web', '\app\controllers\index\WebController', 'index');
        $this->req('/^\/web\/panel.*$/', '\app\controllers\index\web\PanelController', 'index', false, true);

        \approot\classes\ResponseCode::code(404);
    }

}
``` 

_________

### Group Routing

``` php
group($url, $request_method, $reg_exp)
```

- `$url` (string|regexp) - URL or regular expression. If use regular expression need to set parameter `$reg_exp` to `true`. Example use regular expression: `"/^\/upload\/post.*$/"`

- `$request_method` (false|array) [default is false] - default all request methods are allowed. Can be array of allow request methods, as example: `['GET', 'POST', 'PUT', 'DELETE']` and other.

- `$reg_exp` (boolean) [default is false] - if is`true` will use regular expression in `$url`.


**Examples**

``` php
<?php
namespace app\config\routing;
use approot\AppRouting;

class Routing extends AppRouting
{

    public function init(){

	if($this->group('/my')){
	     $this->req('/my', '\app\controllers\my\IndexController', 'index');
	     $this->req('/my/post', '\app\controllers\my\PostController', 'index');
	}

        \approot\classes\ResponseCode::code(404);
    }

}
```

``` php
<?php
namespace app\config\routing;
use approot\AppRouting;

class Routing extends AppRouting
{

    public function init(){

	if($this->group('/my', ['POST','GET'])){
	     $this->req('/my', '\app\controllers\my\IndexController', 'index', ['GET']);
	     $this->req('/my/post', '\app\controllers\my\PostController', 'index', ['POST']);
	}

        \approot\classes\ResponseCode::code(404);
    }

}
```

``` php
<?php
namespace app\config\routing;
use approot\AppRouting;

class Routing extends AppRouting
{

    public function init(){

	if($this->group('/^\/my.*$/', false, true)){
	     $this->req('/my', '\app\controllers\my\IndexController', 'index', ['GET', 'POST', 'PUT']);
	     $this->req('/my/post', '\app\controllers\my\PostController', 'index', ['POST']);
             $this->req('/my/post/user', '\app\controllers\my\post\UserController', 'index');
	}

        \approot\classes\ResponseCode::code(404);
    }

}
```




