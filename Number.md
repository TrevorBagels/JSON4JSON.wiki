# number
The number type is used for numbers, both floating and integer. 

## Rules

* `int` (bool) - Set to `false` by default. If true, the number will automatically be converted to an integer. Otherwise, it will always be a float, even if there are no decimal values. 
* `min` (number) - The minimum value of this number. This is set to -infinity by default.
* `max` (number) - The maximum value of this number. This is set to infinity by default. *Note: The number will automatically be converted to fit into the min/max range)
* `multiplier` (number) - A value to multiply this value by. Default is 1.
