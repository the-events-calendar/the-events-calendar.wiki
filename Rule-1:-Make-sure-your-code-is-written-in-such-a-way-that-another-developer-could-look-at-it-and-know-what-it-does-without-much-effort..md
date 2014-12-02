This includes not making overly complex or nested loop structures and conditional statements -- remember to K.I.S.S. (Keep It Simple, Stupid!). 

**Ex. 1, Nested levels & excess comparisons**

Wrong:

	// too many nested levels and convoluted logic
	if (  ! empty ( $date ) && ( $date > $date1 || $date < $date2 ) ) {
		if ( $date > $date1 ) {
			// do something
		} else if ($date < $date2 ) {
			// do something else
		}
	} else {
		if ( empty ( $date) ) {
		return false;
	}
}

Right:

	// this does the exact same thing!
	if ( empty ( $date ) ) {
		return false;
	}

	if ( $date > $date1 ) {
		// do something
	else if ( $date < $date 2 ) {
		// do something else
	}

**Ex. 2, Sacrificing readability for being clever**

Wrong:

	// believe it or not, this is all in one line:
	$template = locate_template( tribe_get_option( 'tribeEventsTemplate', 'default' ) == 'default' ? 'page.php' : tribe_get_option( 'tribeEventsTemplate', 'default' ) );

Right:

	// this does the same thing.. a few extra lines, but it’s far more readable:
	$tribe_events_template = tribe_get_option( 'tribeEventsTemplate', 'default' );
	if ( $tribe_events_template == 'default' ) {
		$tribe_events_template = 'page.php';
	}
	$template = locate_template( $tribe_events_template );
