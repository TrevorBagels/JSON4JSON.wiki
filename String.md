# String
The string type is the default type for when a type isn't supplied to a property in the rules file. 

## Rules
* `"mustContain"` (string) - Throws an error if the string doesn't contain the matching text
* `"minLength"` (number) - Sets the minimum length of the string. If the string doesn't meet the required length, an error will be thrown.
* `"maxLength"` (number) - Sets the maximum length of the string. If this length is exceeded, the string will automatically cut off excess text.
