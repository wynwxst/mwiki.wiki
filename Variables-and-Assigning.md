# Variables
Programmers familiar with variables may wish to skip the first few sentences. Any programmer will be using variables to store containers of data in a type of their choice. Variables can then be referenced by name. So let's look at an example!

### Working with variables

For the larger part, variable rules in mutability and changeability are the same regardless of static or dynamic:
```maven
#ruleset(typing="dynamic")

apples = 7 // variables are immutable by default meaning the value cannot be changed

apples = 9 // this will throw an error because apples cannot be changed

// So how do we modify variables?

// using the mut/var keyword!

var oranges = 10

oranges = 20 // this is changeable because it was declared as var <name> = <value>

// you can also use mut as it as an alias of var

mut grapes = 13 // same thing as var grapes = 13
```


# Assigning
You have already assigned a variable above, grapes to 13, oranges to 10 then 20, etc. However Static typing has a few more fun things included:
```
#ruleset(typing="static")
// Annotating the type
oct: i32 = 8 // in static this is the same as oct = 8 where i32 is the automatic type
// the only difference is you annotate the type


// So what is annotation useful for?

// You can't always be sure about what type you'll receive if you leave it to automatic typing, annotation helps to ensure you are receiving the right type

my_string: String = 7 // Say you forgot to convert your number into a string

// This would throw an error as my_string expected your annotated type of String but received a Number (i32)

// To fix this:

my_string: String = "7"

println("Want to hear a bad joke?")

println("Why is 8 afraid of 7?")

println("Because " + my_string + " " + String(oct) + " 9" ) // if this looks confusing to you, it is going to be covered right after primitives!
// Essentially this line produces: Because {my_string} {oct as a String} 9
// Which by inserting the values of each variable becomes Because 7 8 9
```