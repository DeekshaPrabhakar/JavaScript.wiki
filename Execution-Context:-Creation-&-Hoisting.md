What's executing is not what's written, JavaScript engine is translating what you've written.

# Execution context
Has 2 phases.
- **Creation phase**
- **Execution phase**

In the creation phase **global object** and keyword "**this**" gets created and assigned. 

And the syntax parser starts parsing your code. As it recognizes variables and functions, it sets up memory space for them. That step is called "**Hoisting**". 

Before code is executed line by line, the JavaScript engine has already created memory space for the variables and functions in your code. Since variables and functions exist in memory, when code is executed line by line it has access to them.

In the creation phase, for functions, the whole function is copied and placed in  the memory. However variables behave a bit differently. For variables **only** space is created and a placeholder "undefined" is set. 

All variables in JavaScript are initially set to undefined.

Values are assigned in the next phase which is the **execution phase.**

```javascript
console.log(greet()); // "Hello"
console.log(name);// undefined instead of throwing error

var name = "Deeksha";

function greet(){
    return "Hello";
}

```

