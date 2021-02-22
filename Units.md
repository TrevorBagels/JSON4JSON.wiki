# Units

Units are not a valid DataType, but rather a category for several other DataTypes. Unit types allow for automatic unit conversion, for instance, converting a config file where every distance measurement looks like this
```json
{
	"someDistance": "32mi",
	"aSmallerDistance": "2ft"
}
```
to something like
```json
{
	"someDistance": 51499,
	"aSmallerDistance": 0.6096
}
```
where units are measured in the developer's preferred measurement, which, in this case, are meters.

Unit types inherit the rules of the `number` type (min/max/multiplier), and these rules are applied *after* the unit conversion is complete.

## Rules
* `unit` - The unit to convert to. This overrides the default unit for this unit type. For instance, the default unit for `time` is `s`. If you wanted this property to give you hours instead of seconds, you could set this rule to `h` and you'd get hours instead of seconds.