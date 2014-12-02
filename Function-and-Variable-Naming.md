Since we’re creating code that is distributed, has been downloaded over 1 million times, and will be installed alongside myriad themes and plugins, it’s very important that you prefix your global namespace definitions with `tribe_` -- so there’s far less chance another plugin’s or theme’s definitions will have the same name.

**Example: Naming a Global Function**

Wrong (not namespaced, uses camelCase): 

	function getEventStartTime() {
		// do something
	}

Right (prefixed with `tribe_`, uses underscores):

	function tribe_get_event_start_time() {
		// do something
	}

**Example: Naming a Class**

Wrong (not namespaced, uses CamelCase):

	class DateUtilities {
		// define some things
	}

Right:

Classes should be namespaced with a hierarchy that is separated by double-underscores (__). The hierarchy is as such: Tribe/Plugin_Abbreviation/Class_Name. In the class name, that translates to:

	// note class name segments should be separated with underscores, not camel-cased, per WP PHP Coding Standards. 
	class Tribe__Events__Date_Utilities {
		// define some things
	}

**Example: An HTML Class Attribute**

Ensure html and css classes and IDs are also prefixed with `tribe-`:

Wrong (not namespaced, uses underscores):

	<input type="text" class="text_field">

Right (prefixed with `tribe_`, uses dashes):

	<input type="text" class="tribe-text-field">