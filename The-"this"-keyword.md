Whenever a function is invoked/run a new execution context is created. 

Each execution context has
- an internal environment where all variables created inside that function lives
- a reference to its outer environment which makes scope chain possible
- "**this**" variable which the javascript engine gives us without us having to declare, invoke or create it

The value of "**this**" depends on where the function is and how it is invoked.

#### Case 1
When a function is created using a function expression or function statement, the value of this points to the global object
```javascript
function hello(){
   console.log(this); //global window object
}
hello();

var hi = function(){
    console.log(this);//global window object
}
hi();
```

- behaves differently in strict and non-strict mode.
