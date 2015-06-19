## Event namespacing

To promote flexible event handling within jQuery, [namespacing events](https://api.jquery.com/event.namespace/) is preferred over prefixing custom event names. 

### Why?

Namespacing allows a developer to add and remove events in an isolated fashion.  CSS-Tricks has [an excellent write-up](https://css-tricks.com/namespaced-events-jquery/) about why they are awesome.

### Namespacing conventions

Namespaced custom events should use the following convention:

```
[event name].[plugin slug].tribe
```

#### `[event name]`

The `[event name]` should be something that indicates the action that is occurring. If saving a ticket, an event name of `save_ticket` would be appropriate - `fry_bacon` would not.


#### `[plugin slug]`

Replace `[plugin slug]` with the appropriate plugin slug.  Examples:

```
$( document ).trigger( 'save_ticket.tec.tribe' );
$( document ).on( 'save_event.events-community.tribe', function() {} );
$( document ).off( 'fetch_events.events-pro.tribe' );
```

Plugin slugs of note:

* The Events Calendar: `tec`
* Events Pro: `events-pro`
* Events Community: `events-community`
* Events Eventbrite: `events-eventbrite`
* Events Facebook: `events-facebook`
* etc.

__NOTE:__ There should be some debate on what the TEC slug should be. Some other options that have been proposed: `events-core`, `the-events-calender`, `events`, and `core`. I'm guessing there'll be more.

#### `tribe`

This is the piece of the namespace that should be present everywhere. It separates our events from those of other plugins.