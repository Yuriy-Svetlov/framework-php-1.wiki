# Model

### Destination

`/models/`

### Description

Model data validation uses this library [https://github.com/webmozart/assert](https://github.com/webmozart/assert)


### Methods

_________
Called when class model Initialisation

``` php
init()
```
_________
Called before model validation

``` php
beforeValidation()
```
_________

For data validation

``` php
rules()
```

- `retunr` (array) - Array must contains data for validation. For creating rules see: [assertions](https://github.com/webmozart/assert#assertions)

Format array

```
  ["rule", 
      ["variables"],
      ["arguments"]
  ],
```

**Example**:

```php
    public function rules(): array {

    	return [

            ["numeric", 
                ["my_variable"]
            ],

            ["integer", 
                ["my_variable_1", "my_variable_2"],
                ["message" => "My custom message!"]
            ],
        
            ["length", 
                ["my_variable_1", "my_variable_2"],
                [9]
            ],

            ["eq", 
                ["my_variable_1"],
                ["my_variable_2", "message" => "My custom message!"]
            ],

            ["lengthBetween", 
                ["my_variable_1"],
                [5, 10, "message" => "My custom message!"]
            ],

            // Using custom method
            ["custom_methods", 
                ["my_function", "my_function2"],
            ],

    	];
    }


    public function my_function(){
        if(1 == 2){
            throw new \InvalidArgumentException("Incorrect value - my_function");
        }
    }


    public function my_function2(){
        if(1 == 2){
            throw new \InvalidArgumentException("Incorrect value - my_function2");
        }
    }
```
_________


Label names for properties in a current model.
   
```php
getLabels()
```
- `return` (array) - Array must contains data of labels names for values in current model  

Format array

```
 [
    "my_variable" => "My label name"
 ]
```

**Examples**:


``` php
    protected function getLabels(): array
    {
        return [
            "value1" => "My label name - 1",
            "value2" => "My label name - 2",
            "value3" => "My label name - 3",
        ];
    } 
```

_________

Getting model error

``` php
getError()
```

- `return` (array) - If occurred error validation, then returned array.

Array structure is:

```
$arr["message"]
$arr["property"]
$arr["class"]
```
_________

Cleans error message characters for template `'/([^\\\:\w \]\[]+)/ui`. May be redefined for own rule or turn off cleans. May be better use `htmlspecialchars($str, ENT_QUOTES | ENT_HTML5, "UTF-8")`

``` php
sanitizeMessage()
```

- `return` (string) - error message

_________


**Example**

``` php
<?php
declare(strict_types=1);
namespace app\models;

use approot\AppModel;



class MyModel extends AppModel
{

    public $my_variable;
    public $my_variable_1;
    public $my_variable_2;


    function beforeValidation(): void{
    	
        // Sanitize variable
        //----------------
        
        //----------------        
    }


    public function rules(): array {

    	return [

            ["numeric", 
                ["my_variable"]
            ],

            ["integer", 
                ["my_variable_1", "my_variable_2"],
                ["message" => "My custom message!"]
            ],
        
            ["length", 
                ["my_variable_1", "my_variable_2"],
                [9]
            ],

            ["eq", 
                ["my_variable_1"],
                ["my_variable_2", "message" => "My custom message!"]
            ],

            ["lengthBetween", 
                ["my_variable_1"],
                [5, 10, "message" => "My custom message!"]
            ],

            // Using custom method
            ["custom_methods", 
                ["my_function", "my_function2"],
            ],

    	];
    }


    protected function getLabels(): array
    {
        return [
            "my_variable" => "My label name - 1",
            "my_variable_1" => "My label name - 2",
            "my_variable_2" => "My label name - 3",
        ];
    } 


    public function my_function(){
        if(1 == 2){
            throw new \InvalidArgumentException("Incorrect value - my_function");
        }
    }


    public function my_function2(){
        if(1 == 2){
            throw new \InvalidArgumentException("Incorrect value - my_function2");
        }
    }

}
```








