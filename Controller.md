# Controller

* AppControllers
* AppControllerAPI

### Destination

`/controllers/`

`/modules/api/v1/controllers/` - as example

## Methods

__________
### AppControllers

Response HTML document output

``` php
render($path_layout, $data, $resp_code, $header)
```

- `$path_layout` (string) - Path to document HTML layout
- `$data` (array) - any data 
- `$resp_code` (bool) [default is false] - Code HTTP response, default 200. If will be 'false' HTTP code will not be setted. 
- `$header` (bool) [default is false] - Header HTTP response, default is 'Content-Type: application/json', if will set 'false' this header will not be sended.

______________
### AppControllerAPI
Response of data in JSON format

``` php
responseJSON($data, $resp_code, $header)
```

- `$data` (array) - JSON data
- `$resp_code` (bool) [default is false] - Code HTTP response, default 200. If will be 'false' HTTP code will not be setted. 
- `$header` (bool) [default is false] - Header HTTP response, default is 'Content-Type: application/json', if will set 'false' this header will not be sended.





Response string data

``` php
responseStr($str, $resp_code, $header)
```

- `$str` (string) - String data.
- `$resp_code` (bool) [default is false] - Code HTTP response, default 200. If will be 'false' HTTP code will not be setted. 
- `$header` (bool) [default is false] - Header HTTP response, default is 'Content-Type: application/json', if will set 'false' this header will not be sended.

__________

Called before сalled action.

``` php
beforeInit($data);
init($data);
afterInit($data);
```

- `$data` (array) - any data 

__________


**Examples**

AppControllers + LoginBySessionFile
``` php
<?php
namespace app\controllers;

use approot\AppControllers;
use approot\App;


class IndexController extends AppControllers
{
    private $base_layout = __DIR__ . '/../views/layouts/index.php';



    function afterInit($data){
        $action = $data["action"];  

        if($action === "index" || $action === "login"){
           \approot\classes\authentication\user\login_middleware\LoginBySessionFile::init();
        }
    }



    public function index()
    {   
        // GET
        //------------------------
        if(App::$request->isGET()){

            $data = [];
            $data["layout"]["title"] = "Hello World!";
            $data["view"]["h1"] = "Header";
            $data["view"]["h2"] = "View";

            return $this->render($this->base_layout, 
            [
                "view" => __DIR__ . '/../views/index/index.php',                
                "data" => $data
            ]);
        }
        //------------------------  

        \approot\classes\ResponseCode::code(404);
    }



    public function login()
    {  
        if(App::$user::isGuest() === false){
            App::$request->redirect("http://".$_SERVER['SERVER_NAME']);
        }

        // GET
        //------------------------
        if(App::$request->isGET()){

            return $this->render($this->base_layout, [ 
                "view" => __DIR__ . '/../views/index/login.php'
            ]);
        }
        //------------------------

        \approot\classes\ResponseCode::code(404);
    }
  
}
``` 

AppControllerAPI + LoginBySessionFile

``` php
<?php
namespace app\modules\api\v1\controllers;

use approot\App;
use approot\classes\authentication\user\login_middleware\LoginBySessionFile;
use app\modules\api\v1\models\index\Login__POST;


class IndexController extends \approot\AppControllerAPI
{


    function afterInit($data){
        LoginBySessionFile::init();
    }


    public function login()
    {  
        if(App::$user::isGuest() === false){
            return $this->responseJSON([
                "error" => "Moved Temporarily", 
                "status" => 302
            ]);             
        }

        // POST
        //------------------------
        if(App::$request->isPOST()){
            $req = App::$request;
            $model = new Login__POST();

            $data = $req::getJSON();
            $model->username = $data["username"];
            $model->password = $data["password"];
            $model->save_login = $data["save_login"];

            if($model->validation() === true){
                if($model->login() === true){
                    return $this->responseJSON(["status" => "OK"]);
                }

                return $this->responseJSON(["status" => "NO"]);
            }

            return $this->responseJSON([
                "status" => "NO", 
                "error" => [
                    "message" => $model->getError()["message"],
                    "property" => $model->getError()["property"],
                ]
            ]);
        }
        //------------------------

        \approot\classes\ResponseCode::code(404);

    }

}
```

AppControllerAPI + LoginByAPI_KEY

``` php
<?php
namespace app\modules\api\v1\controllers;

use approot\App;
use approot\classes\authentication\user\login_middleware\LoginByAPI_KEY;


class UserController extends \approot\AppControllerAPI
{
    private $req;


    function afterInit($data){
        $this->req = App::$request;
    }


    public function user()
    {   
        $model = new \app\modules\api\v1\models\user\UserModel__GET();
        $model->userid = $this->req::getParamGET('userid');

        // GET
        //------------------------
        if($model->validation()){
            return $this->responseJSON($model->getData()); 
        }
        //------------------------

        return $this->responseJSON($model->getErrorModel()); 

        \approot\classes\ResponseCode::code(404);
    }



    public function friend()
    {
        LoginByAPI_KEY::init();
        
        if(App::$user::isGuest() === true){
            return $this->responseJSON([
                "error" => "Authentication required", 
                "status" => 401
            ]); 
        }

        // GET
        //------------------------
        if(App::$request->isGET()){
            $model = new \app\modules\api\v1\models\user\FriendModel__GET();
            $model->userid = $this->req::getParamGET('userid');

            if($model->validation()){
                return $this->responseJSON($model->getData());                
            }

            return $this->responseJSON($model->getErrorModel());
        }
        //------------------------

        \approot\classes\ResponseCode::code(404);
    }

}
```
