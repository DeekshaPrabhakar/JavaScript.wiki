Whenever a function is invoked/run a new execution context is created.

Each execution context has

- an internal environment where all variables created inside that function lives
- a reference to its outer environment which makes scope chain possible
- "this" variable which the javascript engine gives us without us having to declare, invoke or create it
- "arguments" which the javascript engine gives us contains lists of all values or parameters that is passed to the function.

```javascript
function greet(firstName, lastName, greeting){
   console.log(firstName);
   console.log(lastName);
   console.log(greeting);
}
greet();//undefined,undefined,undefined
greet("Deeksha"); //Deeksha, undefined, undefined
greet("Deeksha", "Prabhakar"); //Deeksha, Prabhakar, undefined
greet("Deeksha", "Prabhakar", "hii"); //Deeksha, Prabhakar, hii

```

In JavaScript, we can invoke a function without passing arguments. Due to hoisting, the variables (parameters passed) will be initialized to undefined. 

Arguments passed will be processed left to right.

In ES6, you can set the default value for an argument so if nothing is passed, the default value will be used like so

```javascript
function greet(firstName, lastName, greeting = 'hi'){
   console.log(firstName);
   console.log(lastName);
   console.log(greeting);
}
greet();//undefined,undefined,hi
greet("Deeksha"); //Deeksha, undefined, hi
greet("Deeksha", "Prabhakar"); //Deeksha, Prabhakar, hi
greet("Deeksha", "Prabhakar", "hii"); //Deeksha, Prabhakar, hii
```

Since all browsers don't support ES6 fully, we can so something like this

```javascript
function greet(firstName, lastName, greeting){
   greeting = greeting || "hi";
   console.log(firstName);
   console.log(lastName);
   console.log(greeting);
}
greet();//undefined,undefined,hi
```

JavaScript engines gives us "arguments" so we can do
```javascript
function greet(firstName, lastName, greeting){
   console.log(arguments);
   if(arguments.length === 0){
      console.log("Missing parameters");
      return;
   }
   console.log(firstName);
   console.log(arguments[0]);//logs first param "Deeksha" in greet("Deeksha");
   console.log(lastName);
   console.log(greeting);
}
greet();
greet("Deeksha");
```