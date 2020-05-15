# Web-config

### Destination

`/config/web.php`


### Bsic configue

``` php
<?php
return [
	'app' => [
                // Place destination error.log
		'error_log' => __DIR__ . '/../runtime/logs/error.log' 
	],

	'debug_panel' => [
                 // URL to debug panel, it can be to change, as example: 'my_url_debug_panhel'
		'panel_url' => 'AdFGFggGHhhHHyhhhbfi9878IK/debug_panhel',
                 
                 // Access allow for IPs to debug panel
		'allow_ips' => ['127.0.0.1', '::1'],
	],

	'models' => [
                // Place destination error_validation.log. When the app is run in "DEBUG", will be write to log.
		'error_log' => __DIR__ . '/../runtime/logs/error_validation.log'
	],

	'logger' => [
		'default' => [
                        // For using standard logging but with change path error.log and other (see: approot\classes\Logger in method init())
			'init' => true
		]
	]
];
``` 
