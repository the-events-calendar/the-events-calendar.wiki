### File Naming

It should also be rare that you need to create a new file. Note that file naming is one of the few areas where we depart from the published WordPress coding standards. 

**PHP Class Files** - `Class_Name.php` (please note, only one class per file. The filename needs to match exactly the final portion of the actual class name, i.e. the portion after the last double underscore)  
**Javascript Files** - `some-descriptor.js` (use a dash to separate segments)

### Directory Naming
It’ll be rare that new directories will need to be created, but please adhere to the following structure:

	plugin-directory/
		src/							← all new code will go in here
			Tribe/						← all the Modern Tribe php classes
				Plugin_Namespace/		← all php classes specific to this plugin
			resources/					← any static assets, including js, css, and images
			templates/					← plugin view files
			functions/					← files containing global functions for public use
				template-tags/			← files containing template tags
			vendor/						← 3rd party libraries should be added here


### Class Naming
Classes should be named with the Modern Tribe namespace ("Tribe"), the plugin namespace ("Events"), and then the classname. Those three parts should be separated by double underscores (which will translate to directory slashes in the autoloader). Since we're using double underscores as namespace separators, you can (and should) use single underscores in the class names. 

The final result should look like this:

`class Tribe__Events__Date_Utilities {} `
is in Tribe/Events/Date_Utilities.php