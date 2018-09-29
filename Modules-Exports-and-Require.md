# Modules

A reusable block of code whose existence does not accidentally impact other code. 

This is a new feature in JavaScript in ES6. It was not there in ES5 so NodeJS gave us the capability to do modules.

NodeJS implements CommonJS modules.

# CommonJS Modules

An agreed upon standard for how code modules should be structured.

[First Class Functions and Function Expressions](https://github.com/DeekshaPrabhakar/JavaScript/wiki/Functions)

# Build a module

```node
//greet.js
function greet() {
    console.log("hello");
}

module.exports = greet;

//app.js
var greet = require('./greet')
greet()
```

require is a function that takes an argument which can be file path or module name.

[Objects](https://github.com/DeekshaPrabhakar/JavaScript/wiki/Objects)

