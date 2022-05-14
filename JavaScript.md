# Getting Started With JavaScript
I am referring to the CS50M Mobile Development With React Native. We need to learn JavaScript before coding in React Native. <br>
All the notes that I have written are some the interesting things to take note!
Java --> JavaScript
## Types
Primitive types are **immutable **: null, undefined, string, number, boolean
Objects are mutable and stored by reference: you can change object and the address is the only 

## Create variables
`const var1 = "hello"; //string` <br>
`const var2 = newFunction() { console.log("yay")}; //function` <br>


### Comparing variables
* == : will coerce the variables, NEVER use this
* === : use this instead to compare the value and the types

## Objects
Objects are mutable and passed by reference. 
`const obj1 ={};`
`const ob2 = obj1;`
Both `obj1` and `ob2` refer to the same reference, and so changing one will change the other.

### Making copies 

