# Authentication


## Authentication types

* Authentication by session files
* Authentication by session located in db (not done)
* Authentication by API_KEY


### Methods

Initialization required before functions call `App::$user::isGuest()` and `App::$user::$user_identify` 

``` php
\approot\classes\authentication\user\login_middleware\LoginBySessionFile::init()
```
Before call need realize `class UserAuthentication implements \approot\classes\authentication\interfaces\UserIdentity` in `app\models`
_____________
Opening user session

``` php
\approot\classes\authentication\user\login_middleware\Login::login($user_data, $save_user_login, $seconds)
```
- `user_data` (array) - User data. Array must contain user id key `id`. Array must contain key `auth_key`.
- `save_user_login` (bool) - Authentication by cookie.
- `seconds` (int) [default is 7776000 seconds = 90 days] - Time of save user cookie for authentication by cookie. 
_____________

Logout — removes user cookie, user session cookie and user session file.

``` php
\approot\classes\authentication\user\login_middleware\Login::logout()
```
_____________

User authentication verification is either guest or not.
``` php
\approot\App::$user::isGuest()
```
- `return` (boolean) - true if user is guest or false otherwise

_____________

Returns user information from array that was passed to `\approot\classes\authentication\user\login_middleware\Login::login`
``` php
\approot\App::$user::$user_identify
```
- `return` (array) - authentication user info

_____________

### Authentication by session files

**Examples**

``` php
<?php
declare(strict_types=1);
namespace app\models;

use approot\classes\authentication\user\login_middleware\LoginByAPI_KEY;




/**
*
*
*/
class UserAuthentication implements \approot\classes\authentication\interfaces\UserIdentity
{



    public static function verifyBySessionCookie(string $id)
    {
        if($id !== "123"){
            return false;
        }

        return [
            "id" => "123", 
            "username" => "admin", 
            //"password" => "admin",
            'ban' => '0',
            "auth_key" => "qwerty-123"
        ];
    }



    public static function verifyByCookie(string $data_cookie)
    {
        // [1] Get from cookie user ID and find in database user ID
        // [2] Check user access (Check fingerprint + other)

        /*
        if($_SESSION['user_ip'] !== $_SERVER['REMOTE_ADDR']){
            // Remove session
            setcookie("PHPSESSID", "", time());
            $_SESSION = [];
            session_destroy();
            return false; 
        }
        */

        if($data_cookie !== "gen_new_key-123"){
            return false;
        }

        return [
            "id" => "123", 
            "username" => "admin", 
            //"password" => "admin",
            'ban' => '0',
            "auth_key" => "gen_new_key-123"
        ];
    }



    public static function verifyByAPI_KEY(string $data_header_auth): bool
    {      

        $api_key = str_replace('API_KEY ', '', $data_header_auth);

        if($api_key !== "45%3rfh./,]!=-&FcvFRDVdvm,kl|z.>?"){

            LoginByAPI_KEY::responseData(NULL, "Invalid API_KEY", 403);
            return false;
        }

        return true; 

    }


}
```


``` php
<?php
namespace app\controllers;

use approot\AppControllers;
use approot\App;




class IndexController extends AppControllers
{


    private $base_layout = __DIR__ . '/../views/layouts/index.php';



    function afterInit(){

        \approot\classes\authentication\user\login_middleware\LoginBySessionFile::init();
    }



    public function login()
    {  
        $view = __DIR__ . '/../views/index/login.php';

        if(App::$user::isGuest() === false){
            App::$request->redirect("http://".$_SERVER['SERVER_NAME']);
        }

        //------------------------
        // GET
        //------------------------
        if(App::$request->isGET()){

            return $this->render($this->base_layout, [ 
                "view" => $view
            ]);
        }else
        //------------------------


        //------------------------
        // POST
        //------------------------
        if(App::$request->isPOST()){

            $req = App::$request;
            $model = new \app\models\index\Login__POST();

            $data = $req::getJSON();
            $model->username = $data["username"];
            $model->password = $data["password"];
            $model->save_login = $data["save_login"];

            if($model->validation() === true){
                if($model->login() === true){
                    return $this->renderJSON(["status" => "OK"]);
                }

                return $this->renderJSON(["status" => "NO"]);
            }

            return $this->renderJSON([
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



    public function logout()
    {  

        if(App::$user::isGuest() === true){
            App::$request->redirect("http://".$_SERVER['SERVER_NAME']);
            return;
        }

        //------------------------
        // GET
        //------------------------
        if(App::$request->isGET()){

            \approot\classes\authentication\user\login_middleware\Login::logout();
            App::$request->redirect("http://".$_SERVER['SERVER_NAME']);            
        }
        //------------------------

        \approot\classes\ResponseCode::code(404);

    }    



}
```

### Authentication by API_KEY

`\approot\classes\authentication\user\login_middleware\LoginBySessionFile::init()`

Initialization required before functions call `App::$user::isGuest()`

