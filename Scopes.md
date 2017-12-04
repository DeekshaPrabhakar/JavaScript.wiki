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

Scope means where can I access a variable. Chain is all the outer environment references that it has access to. So when a variable's value is not available in the current scope, it goes to the outer scope deep until global.

## Execution Context:
When a program runs, it builds up storage systems for holding the variables and their values. These in-memory scope structures are called execution contexts.

A new execution context is created every time you run a function. Depending on how many times a function is called for each lexical scope there may be many execution contexts created during execution or none.

### Execution Context vs Lexical Scope
- Execution context are built as the code runs not as its typed.
- Different rules govern the access rules to variables.

