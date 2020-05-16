# Other useful things



**Get web config**

`\approot\App::getConfig()`


***

**Write log in log error without exception**

`\approot\classes\Logger::sendToLog(string $msg)`


***
**Checking HTTP request method**

`\approot\classes\Request::isGET`

All 

```
isGET
isPOST
isPUT
isHEAD
isDELETE
isPATCH
isOPTIONS
```

***

**Send response HTTP code**

`\approot\classes\ResponseCode::code($code)`

***
**HTML sanitize**

`\approot\classes\Sanitize::html_sanitize(string $str)`

on based

`htmlspecialchars($str, ENT_QUOTES | ENT_HTML5, "UTF-8")`

***


**Remove all symbols except** `\\\:\w \]\[`

`\approot\classes\Sanitize::del_all_except(string $str)`

on based

`preg_replace('/([^\\\:\w \]\[]+)/ui', " ", $msg)`

***

**Deny all IP except there in array**

``` php
if (!in_array(@$_SERVER['REMOTE_ADDR'], ['127.0.0.1', '::1', '105.73.67.143'])) {
	http_response_code(404);
	die();
}
```
***

**Allow only HTTPS requests**

``` php
if (isset(@$_SERVER['HTTPS']) === false || @$_SERVER['HTTPS'] === 'off') { 
	http_response_code(404);
	die();
}
```

***



