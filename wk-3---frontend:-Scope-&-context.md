# Desk research: Scope & context

## Scope
Scope refers to the visibility of variables in the javascript code: which functions can see which variables

### 🌏  Global variables
All functions can  see variables that are not in another function. 
Variables that are not in any function are called: **global variables**.

```
var genre = "Pop";
    
function myGenre() {
    console.log(genre);
}

console.log(genre); // console says "Pop"
myGenre(); // console says "Pop"
```
### 🏠 local variables
When you put a variable in a function, everything outside of that function can not read it. The value of the variable will be "undefined" when you use it.
You can use the variable in the function itself. These variables are called: **local variables**.
```   
function myGenre() {
    var genre = "Pop";
    console.log(genre);
}

console.log(genre); // console says: Uncaught ReferenceError: genre is not defined
myGenre(); // console says: "Pop"
```

The benefit of a global variable is that you can use it in multiple functions. That way you don't have to make that variable in every function.



## Context

## Used sources
