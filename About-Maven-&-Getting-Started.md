Maven is a language designed with 5 core principles
1. Simplicity and readability
2. A language that anyone can start with
3. Ability to do anything, be it low level or high level (Restrict Nothing)
4. Customizable
5. Safe


# Typing

With this in mind Maven is hybrid-typed, for programmers familiar with typing, you may wish to skip this section.

Typing is essentially the behavior of variables and if the behavior can be changed. To put it in a real life context, using each variable as a box or container:

Dynamic typing is where a container does not have a label on it, apples can be put, oranges can be put, etc

Static typing is where a container has a label, only apples can be put or only oranges can be put but never both at once

# Getting Started
// add init later on when Maven is finalized


Every Maven (.mvn) file requires you to declare the typing either in `Solution.mvn` (which affects the project settings) or within the file itself, let's look at a quick Hello World example with examples of typing:


### Dynamic 

```maven
#ruleset(typing="dynamic") // #ruleset(typing="yourtyping") the only supported typings are 'static' or 'dynamic'
// the ruleset declaration can be anywhere.

// by the way, see how I'm putting '//' before every line that doesn't look like code? 

// '//' is a comment where you can put literally anything until the end of the line

// For example

// My comment is very 
long 
//^ This would produce an error as it is not within one line

// Unlike most low level languages, maven does not have the concept of an entry point, anywhere and everywhere is your code!

var my_variable = 7 // this has an official type of int32 (this will be looked at closer in the primitives section)

my_variable = "Hello World" // replacing the int32 type with a String would raise an error in a static typing scenario

println(my_variable) // println is a function that outputs a String to the console, my_variable is passed as a string
// Output: Hello World
```

### Static
```maven
#ruleset(typing="static")

var my_variable = 700 // Once my_variable is set as an int32, it's cannot be changed

println(my_variable) // println also has support for any argument that is convertible into a String or you provide a converter for it!
// Output: 700
```

### Why the hybrid typing?
Hybrid typing is extremely uncommon as per my research, the reason I wanted Maven to have hybrid typing is so that programmers can start with dynamic typing as a playground for simple high level operations then be able to learn low level operations with a huge reduction in the learning curve, because the language will still be the same old fun Maven!



