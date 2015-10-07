## Event namespacing

To promote flexible event handling within jQuery, [namespacing events](https://api.jquery.com/event.namespace/) is preferred over prefixing custom event names. 

### Why?

Namespacing allows a developer to add and remove events in an isolated fashion.  CSS-Tricks has [an excellent write-up](https://css-tricks.com/namespaced-events-jquery/) about why they are awesome.

### Namespacing conventions

Namespaced custom events should use the following convention:

```
[event name].tribe
```

#### `[event name]`

The `[event name]` should be something that indicates the action that is occurring. If saving a ticket, an event name of `save-ticket` would be appropriate - `fry-bacon` would not.

#### `tribe`

This is the piece of the namespace that should be present everywhere. It separates our events from those of other plugins.