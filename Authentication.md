# Authentication


## Authentication types

* Authentication by session files
* Authentication by session located in db (not done)
* Authentication by API_KEY

## Authentication by session files



`\approot\classes\authentication\user\login_middleware\LoginBySessionFile::init()`

Initialization required before functions call `App::$user::isGuest()` and `App::$user::$user_identify` 



