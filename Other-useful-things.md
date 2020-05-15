# Other useful things



Get web config

`\approot\App::getConfig()`


***

Write log in log error without exception

`\approot\classes\Logger::sendToLog(string $msg)`


***
Checking HTTP request method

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

Send response HTTP code

`\approot\classes\ResponseCode::code($code)`

***

`\approot\classes\Sanitize::html_sanitize(string $str)`


***


Remove all symbols except `\\\:\w \]\[`

`\approot\classes\Sanitize::del_all_except(string $str)`

***





