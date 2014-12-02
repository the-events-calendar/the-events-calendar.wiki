### When to Create Functions
If there is a piece of code that is frequently referenced throughout the addons, or could be useful to users who want to create custom templates or addons, that’s when it’s appropriate to create a global function. 

Keep in mind that whenever a global function is created and released, from that point on, it’ll be “in the wild”. Customers may be using it in their themes or plugins, and we will need to support it from that point on. With this in mind, please be sure not to create unnecessary functions that we won’t want to support.

### Where to Put Function Code
There are template tag files for most areas of the plugin. They are located in the `template-tags/` directory. Take care in selecting the appropriate file for your new function, and place the new function at the end of the file. If it closely references another function in the file, place it next to that function.

It’s usually appropriate to place the logic for a function into a class, and then use a function as a wrapper for the class method. When you have some code that you’d like to make publicly available, but it would also make sense as a method of one of our classes, you should make the method within the class, and then make a global function that calls that method and returns its result.

### Echo or Return?
When a function returns a scalar value that might be used in templates, be sure to return the value instead of echoing it. There is no need to take `$echo` as a boolean argument to the function; if a user wants to echo the value, they can simply directly echo the function’s result in their template.

### Applying Filters to the Result
Note that whenever you create a global function, be sure to run `apply_filters()` on the result before it’s returned.

The filter should have the same name as the function, and should be passed the return value, followed by (at minimum), all parameters that were passed to the function initially.