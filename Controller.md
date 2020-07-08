# Controller

### Destination

`/controllers/`

### Methods

______________
Response of data in JSON format

``` php
renderJSON($data, $resp_code, $header)
```

- `$data` (array) - JSON data
- `$resp_code` (bool) [default is false] - Code HTTP response, default 200. If will be 'false' HTTP code will not be setted. 
- `$header` (bool) [default is false] - Header HTTP response, default is 'Content-Type: application/json', if will set 'false' this header will not be sended.

__________


Response HTML document output

``` php
render($path_layout, $data, $resp_code, $header)
```

- `$path_layout` (string) - Path to document HTML layout
- `$data` (array) - any data 
- `$resp_code` (bool) [default is false] - Code HTTP response, default 200. If will be 'false' HTTP code will not be setted. 
- `$header` (bool) [default is false] - Header HTTP response, default is 'Content-Type: application/json', if will set 'false' this header will not be sended.

__________



Response string data

``` php
renderStr($str, $resp_code, $header)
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

``` php
<?php
namespace app\controllers;

use approot\AppControllers;
use approot\App;


class DebugController extends AppControllers
{

    private $base_layout = __DIR__ . '/../views/layouts/index.php';



    public function index()
    {

        //------------------------
        // GET
        //------------------------
        if(App::$request->isGET()){
            
            $model = new \app\models\Index__GET();

            if($model->validation() != false){
                $data = $model->getData();

                return $this->render($this->base_layout, 
                [
                    "data" => $data
                ]);
            }  

            return $this->renderStr($model->getError()["message"]);          
        }
        //------------------------  


        \approot\classes\ResponseCode::code(404);
    }



    public function errorLog()
    {

        $req = App::$request;
        $view = __DIR__ . '/../views/index/index.php';

        //------------------------
        // GET
        //------------------------
        if($req->isGET()){
            $model = new \app\models\ErrorLog__GET();
            $model->number = $req::getParamGET("number");

            if($model->validation() != false){
                $data = $model->getData();

                return $this->render($this->base_layout, 
                [
                    "view" => $view,
                    "data" => $data
                ]);
            }

            return $this->renderStr($model->getError()["message"]);
        }
        //------------------------


        \approot\classes\ResponseCode::code(404);
    }


}
``` 

``` php
<?php
namespace app\controllers;

use approot\AppControllers;
use approot\App;


class MyController extends AppControllers
{

    // If need use the method
    protected function afterInit($data){
         $action = $data["action"];       
        if($action === "index" || $action === "post"){
           // Do something
        }       
    }


    public function index()
    {
        $req = App::$request;

        //------------------------
        // GET
        //------------------------
        if(App::$request->isGET()){

            $model = new \app\models\MyModel();
            $model->number = $req::getParamGET("number");

            if($model->validation()){
                return $this->renderJSON(["status" => "OK"]);
            }

            return $this->renderJSON([
                "status" => "NO", 
                "message" => $model->getError()["message"],
            ]);

        }
        //------------------------  

        \approot\classes\ResponseCode::code(404);
    }



    public function post()
    {
        $req = App::$request;

        //------------------------
        // GET
        //------------------------
        if(App::$request->isGET()){

            $model = new \app\models\MyModel();
            $model->number = $req::getParamGET("number");

            if($model->validation()){
                return $this->renderJSON(["status" => "OK"]);
            }

            return $this->renderJSON([
                "status" => "NO", 
                "message" => $model->getError()["message"],
            ]);
        }
        //------------------------  

        \approot\classes\ResponseCode::code(404);
    }

}
```