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