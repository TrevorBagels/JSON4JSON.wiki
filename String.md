# String
The string type is the default type for when a type isn't supplied to a property in the rules file. 

## Rules
* `"mustContain"` : `"matching text"` - Throws an error if the string doesn't contain the matching text
* `"minLength"` : `0` - Sets the minimum length of the string. If the string doesn't meet the required length, an error will be thrown.
* `"maxLength"` : `100` - Sets the maximum length of the string. If this length is exceeded, the string will automatically cut off excess text.
