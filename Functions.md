Always returns a value (default is undefined)

###Pre-defined Functions

- **parseInt**
- **parseFloat**
- **isFinite**
- **isNaN**
- **encodeURI() & encodeURIComponent()**
- **decodeURI() & decodeURIComponent()**
- **eval**
- **alert**

###Scope of Variables

Variables are defined in function scope not block scope.

Variables inside a function are called local variables and the ones outside are global. If inside a function, a variable is not declared and is used, it is automatically assigned to global scope.

````javascript
function dayOfMonth(){
    today = "Tuesday";
}
console.log(today);//logs undefined since variable is not defined yet
dayOfMonth();
console.log(today);//logs "Tuesday" and today is a global variable
````

Functions are data
````javascript
function welcome(){
    console.log("Hello world!");
}
````

**Function literal notation**
````javascript
var welcome = function(){
    console.log("Hello world!");
}
````

###Anonymous Functions
