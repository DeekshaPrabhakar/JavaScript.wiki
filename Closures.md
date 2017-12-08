Every function has access to all variables from all the scopes that surround it.

A closure is any function that somehow remains available even after those outer scopes have returned.

```javascript
function greet(greeting){
    return function(name){
        console.log(greeting + " " + name);
    }
}

var personGreet = greet("Hii");
personGreet("Deeksha");
```

Here "Hii" is still available even after the function greet executed and returned. The JavaScript engine keeps the variables environment available for a function even after the execution context is popped off the stack if the variables are referenced in other places.

Most commonly asked interview question about closure

```javascript
function test(){
   var arr = [];
   for(var i = 0; i < 3; i++) {
      arr.push(function(){
          console.log(i);
      });
   }
   return arr;
}

var t = test();
t[0]();
t[1]();
t[2]();
```

Here all 3 invocations will log 3. This is because when the function test() is invoked, the anonymous function is not invoked, just created and pushed to the array.

When the inner function is invoked, i would be 3 coming out of for loop. When asking for parent scope variable, value will 
always be the current value, not when the inner function was created. Here "i" is called free variable.

To fix this in ES5, current version of JavaScript, we need to have a separate execution context to hold i. So we can use IIFE 

function test(){
   var arr = [];
   for(var i = 0; i < 3; i++) {
      arr.push((function(j){
          return function(){
             console.log(j);
          }
      }(i)));
   }
   return arr;
}

var t = test();
t[0]();
t[1]();
t[2]();


To fix this, in ES6 we can use let which is block scoped.

```javascript
function test(){
   var arr = [];
   for(var i = 0; i < 3; i++) {
      let j = i;
      arr.push(function(){
          console.log(j);
      });
   }
   return arr;
}

var t = test();
t[0]();
t[1]();
t[2]();
```

# Use of closures

## Function factories

```javascript
```