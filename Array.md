# array
The `array` type, or list, is used for, as the name implies, lists/arrays (really it's just lists, it doesn't do NumPy arrays yet.) Multi-dimensional lists *are* supported. 

## Rules

* `rule` (object) - This is the rule to use for each item in the list. The value of this rule is treated like another property rule, so you'll need to specify the type `t` and whatnot.

* `minLength` (number) - The minimum length of the list. If it doesn't meet this length, an error will be thrown. (Default is 0)
* `maxLength` (number) - The maximum length of the list. The list will be trimmed to this length if it exceeds it.

## Index specific rules

You can set up rules for specific indexes, it's as simple as adding another rule called `"rule#index"`, where `index` should be replaced with the index you want to use. This is how one would go about creating multi-dimensional lists.




***

**Note:** *This will probably be renamed to "list" in the near future, as lists and arrays are not the same in python.*