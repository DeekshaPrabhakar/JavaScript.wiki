## Lexical Scope
is the regions in your source code where you can refer to a variable by name without getting errors.

With no functions at all in a program there is only one scope which is the **GLOBAL SCOPE**.

JavaScript uses function scope.

or

A new lexical scope is created every time a function is defined. (curly braces below)

```javascript
var greeting = function(){
var name = "Deeksha";
console.log("Hello " + name);
};
```

## Scope Chain
Nested functions have access to it's scope and it's parent's scope. This scope chain can go as deep as possible.

