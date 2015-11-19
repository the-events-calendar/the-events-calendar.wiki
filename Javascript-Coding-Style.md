All javascript should be well documented. Functions, namespaces should adhere to the jsdoc 3 standard, available here: [[http://usejsdoc.org/about-getting-started.html]].

Inside functions declare additional comments with the // syntax.

Variable declarations should be comma separated:

	var v, x, y;
	
	var $this = $(this),
	    $that = $(that),
	    i = 0;

_**NOTE:** Watch for implicit globals when declaring your variables. This is a very common issue, especially with iterators in javascript loops. Leaking these to global scope can yield unexpected results._

Utility functions, state, tests and options for the main plugins should be stored in `tribe-events.js` and `tribe-events-pro.js`. 

If functions or portions of functionality move between plugins, make sure all associated js code moves to that new area with them.

## Naming conventions

### Variables

* Variables should use snake case (i.e. `i_like_bacon`)
* Variables that are jQuery objects should be prefixed with a `$` (i.e. `$body`)
