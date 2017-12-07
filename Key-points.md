# Single Threaded
One command is being executed at a time.

# Synchronous Execution
One at a time and in order that it appears.

JavaScript is single threaded, synchronous execution in its behavior.

# Execution Stack
Every time a function is called a new execution context is created for that function. The this variable is created for that function. The variables and functions are created in the creation phase within that execution context. And then the code is executed line by line.

Every time a function is invoked, even if it's calling itself, a new execution context is created and put on top of the execution stack, and once it finishes running is popped off the stack. And what is on top of the execution stack is what is currently running, line by line, synchronously.

# Asynchronous
more than one at a time. 

Click events, callback when action complete, ajax requests etc.. Since JavaScript is synchronous how does it handle all this?

When we talk about JavaScript, the JavaScript engine itself, it exists with other things in the browser like the rendering engine responsible to render content on page or the HTTP request module that goes out and gets requested data that are all the elements running in the browser. JavaScript engine has hooks to these modules to get available functionality. While all these are running asynchronously inside the browser, what's happening inside the JavaScript engine is synchronous.

# Event Queue
Full of events that are happening. If event on browser needs to be notified to JavaScript engine, that's put on the event queue like button click, http request etc.. 

When the execution stack is empty, JavaScript periodically looks at the event queue. If an event is present, it looks if handler exists and if it does it invokes the function which then create a new execution context and places itself on the execution stack. Once done, its popped off and then event queue is checked and so on.

**The event queue won't be processed until the execution stack is empty.** That means long running functions can actually interrupt events being handled.

So it isn't really asynchronous. Browser is putting events in event queue, but the code is still being run line by line.

# Namespace
is a container for variables and functions. It's used to keep variables/functions with same names separate and also to not pollute the global space.

```javascript
var greeting = "Hii";
var greeting = "Namaste";
console.log(greeting); //will log "Namaste"
```
JavaScript doesn't have namespace but we can fake it with objects.

```javascript
var english = { greeting : "Hii" };
var hindi = { greeting : "Namaste" };
console.log(english.greeting);
```
Can go as deep with the objects.

# Function Overloading
In object oriented languages like C#, Java etc., we can many functions of same name with different number of arguments or arguments type. This will allow us to do different things depending on arguments and their type.

In JavaScript this cannot be done since functions are objects. 

One pattern to achieve something similar is below.

So instead of doing this

```javascript
function greet(firstName, lastName, language){
   language = language || "english";
   if(language === "english"){
      console.log("Hi " + firstName + " " + lastName;
   }

   if(language === "hindi"){
      console.log("Namaste " + firstName + " " + lastName;
   }
}
greet("Deeksha", "Prabhakar", "english");
greet("Deeksha", "Prabhakar", "hindi");
```

we can do something like this

```javascript
function greet(firstName, lastName, language){
   language = language || "english";
   if(language === "english"){
      console.log("Hi " + firstName + " " + lastName;
   }

   if(language === "hindi"){
      console.log("Namaste " + firstName + " " + lastName;
   }
}

function greetInEnglish(firstName, lastName){
   greet(firstName, lastName, "english");
}

function greetInHindi(firstName, lastName){
   greet(firstName, lastName, "hindi");
}

greetInEnglish("Deeksha", "Prabhakar", "english");
greetInHindi("Deeksha", "Prabhakar", "hindi");
```

# Automatic Semicolon Insertion

Semicolons are optional in core JavaScript. So the javascript engine tries to be helpful by automatically inserting semicolon after a carriage return. 

This can be dangerous especially in the care of carriage return.

It's better you always put the semicolon and not let JavaScript engine do it for you. Why let's see an example.

```javascript
function getPerson(){
   return 
   {
      name: "Deeksha"
   }
}
console.log(getPerson());//logs "undefined"
```

Here we get undefined instead of the object with name in it.

This is because when the javascript engine saw a new line character (carriage return) after the return statement, it assumed its the end of the statement and inserted a semicolon, which indeed makes the function return.

```javascript
function getPerson(){
   return;
   {
      name: "Deeksha"
   }
}
console.log(getPerson());//logs "undefined"
```

To avoid this we should move the object literal start curly braces to the previous line

```javascript
function getPerson(){
   return {
      name: "Deeksha"
   }
}
console.log(getPerson());//logs { name: "Deeksha" }
```

Here it sees a space and then curly brace, so it will not automatically insert semicolon.

So it's best practice to always put your opening curly brace for any if, for, while etc. in the same line so you can avoid this behavior of javascript.

