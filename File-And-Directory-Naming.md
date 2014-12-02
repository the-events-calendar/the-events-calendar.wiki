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

[[File Naming]]