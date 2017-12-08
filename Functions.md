# In JavaScript, functions are objects.

## First class functions
Everything that can be done with other types can be done with functions like assign them to variables, pass them as arguments, create them on the fly etc...

Always returns a value (default is undefined)

Function is a special type of object since it has all the features of a normal object and some other special properties. 

Function can be modeled as having 2 properties
- name : which is optional, without name functions are called anonymous
- code: all the text of code that's written
And the code property is invocable.

Since functions are objects you can attach properties and methods to it.
```javascript
function iPhone(){
   console.log("wow");
}
iPhone.version= "10";
console.log(iPhone.version);//10
```

## Function Expression
Code that results in a value. It doesn't have to save to a variable.
```javascript
console.log(1 + 2);// 1+ 2 is an expression
var a = 1;// a = 1 is an expression too
var anonymousiPhone = function(){ 
   console.log("wow");
}
//For the anonymous function a new function object is created and 
//returned to which anonymousiPhone is pointing to. So its an expression.
```

## Function Statement
Code that does not return a value and does some work.
```javascript
var a;
if(a === 3) // this is a statement
function iPhone(){ // is an statement coz it doesn't return anything
   console.log("wow");
}
```

### Fact check

```javascript
iPhone();

function iPhone(){ 
   console.log("wow");//"wow" is logged
}
```
This works fine coz during execution context creation phase, function in its entirety is hoisted, so you can call it before the function definition.

Now see this:
```javascript
anonymousiPhone();// gives Uncaught typeerror, anonymousiPhone is not a function

var anonymousiPhone = function(){ 
   console.log("wow");
}
```
This happens coz anonymousiPhone is a variable and during execution context creation phase only variable memory space is created and set to undefined. 

**So function expressions are not hoisted.**

A function is an object and using function expression we can create a function object on the fly and passed it as arguments. This is possible because of first class functions.

```javascript
function greet(pObj){
    pObj();
}
greet(function(){ 
   console.log("Hello");
});
```

### To Note:
Since functions are objects, when passed as arguments its passed by reference. So any change you make to the function object will be reflected everywhere.

### Pre-defined Functions

- **parseInt**
- **parseFloat**
- **isFinite**
- **isNaN**
- **encodeURI() & encodeURIComponent()**
- **decodeURI() & decodeURIComponent()**
- **eval**
- **alert**

### Scope of Variables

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

### Callback function
   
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
### Anonymous Functions
Are functions without a name and it's uses are as:
- **callback functions** and 
- **self-invoking functions**

````javascript
function(){
    console.log("I am an anonymous function");
}
````

### Immediately Invoked Function Expression (IIFE)
Is invoking a function immediately after creating it. Best suited for initialization or one time tasks.

````javascript
var phone = function(){
   return "iPhone X";
}();

console.log(phone);//log "iPhone X"
```

You cannot have just a function statement by itself

````javascript
function(){
    console.log("Hello, there."); //Uncaught SyntaxError: Unexpected token
}
````

The syntax parser sees the word function and expects a name. 

If we need a function expression, we need to wrap this in brackets 

````javascript
(function(){
    console.log("Hello, there.");
});
````
For IIFE we invoke it like so

````javascript
(function(){
    console.log("Hello, there.");
}());
````

JavaScript engine knows anything inside brackets() is an expression which returns a value and treats the inside function as an expression.

The outer brackets() is only to trick the syntax parser to not throw an error.

You can either invoke the function inside or outside. Both works

````javascript
(function(){
    console.log("Hello, there.");
})();
````

### Inner/Private Functions:
Are functions defined inside other functions to achieve encapsulation and keep global namespace clean by avoiding name collisions

````javascript
function person(pObj){
    var canVote = function(age){ //private function
        return age >=18 ;
    };
    var str = canVote(pObj.Age) ? pObj.Name + " can vote" : pObj.Name + " cannot vote";
    return str;
}

person({"Name" : "Siri" , "Age" : 16 }); //returns "Siri cannot vote"
canVote(12); //returns "canVote is not defined"

````

**Functions can return functions**

````javascript
function greeting(pObj){
    return function(){ 
        console.log("Hello " +  pObj.Name);
    };
}

greeting({"Name" : "Siri" }); //returns "Hello Siri"


````