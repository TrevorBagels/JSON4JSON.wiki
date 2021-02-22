# Rules
Rules are used to configure how a JSON file should be loaded.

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
