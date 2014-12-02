When a global function or hook needs to be renamed or taken out of use, please take the following steps:

* For functions, move the function to the `deprecated.php` file  
* Place an `@deprecated` phpDoc docblock tag in the documentation for the function or hook  
* Place an `@todo` in the phpDoc docblock that describes when to remove the function. It should be a minimum of two versions into the future.  
* For functions, run WordPress' `_deprecated_function()` just inside function  
* For hooks, check `has_filter()`, and if it returns true, run the WordPress `_deprecated_function()` just above the hook  

_**NOTE:** private and protected class members don’t need to be deprecated._
