## Key prefixes

* $ - used to define special variables, such as $prompt or $arg
* $$ - used to reference custom variables
* $$. - reference a variable that is connected to a parent
* @ - sets the default rule for an object
* @@ - sets JSON4JSON settings, such as the `logging` level or the `tracebackLogging` option.

A `.` can be added after a prefix to specify how many parents up something is. A single `.` means that it's the first parent of the object, while the absence of a `.` will indicate that the variable or default rule is local, within the object.

## Reserved property names
These are names of properties that are generated, but probably serve no use to you. Don't try using these as property names, or stuff might break.
* `_defaults`
* `_uid`
* `_parent`
