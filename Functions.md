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

Functions are data and can be passed as parameters to another function.
````javascript
function welcome(){
    console.log("Hello world!");
}

function one(){
    return 1;
}

function two(){
    return 2;
}

function add(one, two) {
   return one() + two();
}
````

**Function literal notation**
````javascript
var welcome = function(){
    console.log("Hello world!");
}
````

###Anonymous Functions
    Are functions without a name and it's uses are as:
- **callback functions** and 
- **self-invoking functions**

````javascript
function(){
    console.log("I am an anonymous function");
}
````

###Callback function
   Is when a function is passed as an argument to another function.
