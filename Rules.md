# Rules
Rules are used to configure how a JSON file should be loaded.

## Basic structure
Within the root of the rules file, every property you'd expect in a config file should be added here. The key of the property should be used as the key, and an object/dictionary should be used as the value. This object will contain a few rules:
* `t` - Short for "type". This is the DataType that this property should match. By default, this value is `"string"`.
* `r` - Short for "required". This specifies whether or not to crash if a property isn't defined. By default, this value is `false`.
* `d` - Short for "default". Use this to specify the default value of this property. If the property isn't found, and `autoAdd` is set to `true` (it's on by default), then this property will be added, and it will be set to this value.
* `autoAdd` - By default, this is `true`. If set to `true`, JSON4JSON will automatically generate this property when loading if it isn't found in the user's config file.
* `varSet` - This can be used to set variables. More info on that [here.](https://github.com/TrevorBagels/JSON4JSON/wiki/Variables)

## Comments
* By using "//" in front of a rule name, JSON4JSON will completely ignore it and all of its contents. This is the method of adding comments to your rules file.

## Default Overrides and settings
* JSON4JSON has a `defaults` property in its instance. These are the modules default settings. You can adjust these settings by adding "@" in front of a rule name in your rules file. An example:

```json
{
	"@unit": {"time": "s"},
	"@logging": 0
}
```

This will set the logging level to 0 (default is 5, which shows only warnings and errors), which logs just about everything. It will also set the default time units to seconds (this doesn't affect distance, since object/dictionary overrides are merged together.)
