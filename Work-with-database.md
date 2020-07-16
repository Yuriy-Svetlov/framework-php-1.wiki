# Work with database


### Example

`/config/web.php`

``` php
return [

	'app' => [
		"dbs" => [
			"db_1" => "/../config/db_1.php",
			"db_2" => "/../config/db_2.php",
                        "db_3" => "/../config/db_3.php",
		],
		"lang" => "en",
		//'error_log' => '/var/log/php/php_errors.log'
		'error_log' => __DIR__ . '/../runtime/logs/error.log',

		"authentication" => [		
			"cookies" => [
				"secure" => false,
				"httponly" => true,
			    "samesite" => "strict",			
			],
		],
	],

	'debug_panel' => [
		'panel_url' => 'AdFGFggGHhhHHyhhhbfi9878IK/debug_panhel',
		'allow_ips' => ['127.0.0.1', '::1'],
	],

	'models' => [
		//'error_log' => '/var/log/php/errors_validation.log'
		'error_log' => __DIR__ . '/../runtime/logs/error_validation.log'
	],

	'logger' => [
		'default' => [
			'init' => true
		]
	]
	

];
```

________


`/config/db_1.php` `/config/db_2.php`  `/config/db_3.php`


``` php
<?php

return [
	"servername" => "",
	"db_name" => "",	
	"username" => "",
	"password" => "",
	"port" => "",
	"charset" => "utf8",
];
```

__________


`/classes/db/Task_db.php`


``` php
<?php
namespace app\classes\db;





class Task_db 
{ 



	const TABLE_NAME = 'task';



    /**
    *
    *
    */
    static function insert(\mysqli $db, string $email){

        $sql = "INSERT INTO " . self::TABLE_NAME . " 
                (email) 
                VALUES 
                (?)";

        $stmt = $db->prepare($sql);

        if(false === $stmt){
            $msg = "Failure prepare query. ";
            $msg .= "errno: (" . $db->errno . ") ";
            $msg .= "error: (" . $db->error . ") ";
            \approot\classes\Logger::sendToLog($msg); 
            return false;
        }

        $bind_param = $stmt->bind_param("s", $email);
        if (false === $bind_param) {
            $msg = "Failure bind param. ";
            $msg .= "errno: " . $stmt->errno . " ";
            $msg .= "error: " . $stmt->error . " ";
            \approot\classes\Logger::sendToLog($msg);
            return false;
        }

        if (false === $stmt->execute()) {
            $msg = "Failure execute query.";
            $msg .= "errno: " . $stmt->errno . " ";
            $msg .= "error: " . $stmt->error . " ";
            \approot\classes\Logger::sendToLog($msg);            
            return false; 
        }

        $stmt->close();

        return true;
    }



}


?>
```

__________

**Use**

``` php
new \approot\AppDB("db_1");
$db_1 = \approot\AppDB::use("db_1");

\app\classes\db\Task_db::insert($db_1, "hello@mail.com");
```








