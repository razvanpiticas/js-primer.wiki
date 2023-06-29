Slowly learning to accept js into my life...

## Variables & Scoping(Lexical/Static)

```
// Global scope (name, getName)
 // Local scope (age)
   // Local scope (location)
 // Local scope (height)
```

location has access to all upper tree levels (location, age, and global: name, getName)

### Leaked Globals
If JS can't find the variable in it's scope it will keep going up until global.
If it reaches global and the variable is NOT defined, it will auto define it! Because why not... facepalm.

### Shadowing
It's ok to define a second variable "name" in the same local scope as age, and it will shaddow the global variable name. (that is if using let)

### Undefined vs Null
- Undefined comes from uninitialized, declared variables.
- Or from assigning a void function result to a variable
- Or by not passing a parameter into a function

I can check against it: 
if (x === undefined)    // 17 equal signs needed...

And I can manually assign undefined to clear a value, but for that "null" should be used! 

### let & const vs (obsolete)var
- "let" is block scoped
- "const" is like in C# (on a ref type you can't change the address but you can change the object's content)
- "var" has several issues: 
  - is function scoped (a var declared in an "if" block is accessible outside the "if" block provided is in the same function.
  - you can redeclare the same variable multiple times :|
  - var declaration (not assignment) gets hoisted above. So if using a var variable before declaration you get undefined instead of the natural reference error. Plus all sorts of weird stuff can happen due to the vars hoisting.

## Functions
Syntax:
```
let function_name = function(){}
```

## Arrays


## Objects

Weird json like syntax. Commas between class members?
```
const restaurant = {
 name: 'ASB',
 guestCapacity: 75,
 guestCount: 0,
 checkAvailability: function (partySize) {
    let seatsLeft = this.guestCapacity - this.guestCount
    return partySize <= seatsLeft
 }
}
```
restaurant is a reference like in C# => same shallow/deep copy behavior (same for passing refs in functions)


