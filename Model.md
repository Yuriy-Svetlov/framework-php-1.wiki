# Model

### Destination

`app\models`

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

Examples:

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

_________

_________







