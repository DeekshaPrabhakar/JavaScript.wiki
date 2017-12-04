```javascript
console.log(name); //Uncaught ReferenceError: name is not defined.
```

In JavaScript, not defined does not mean undefined.

# undefined
Is a special value (keyword) in JavaScript which means that the variable is declared but not set.

```javascript
console.log(name); // undefined
var name = "Deeksha";
```

Since its a special value, we can use it for comparisons like so
```javascript
var name;
if(name === undefined) {
   console.log("name is undefined!");
}
else {
   console.log("name is defined!");
}
```
You can set a variable to undefined but its better not to because you cannot say the difference if it is undefined because you set it or the JavaScript engine did because you had not set any value to it. 

So best avoid setting variable value to undefined so it always means you have not set a value to a variable.
