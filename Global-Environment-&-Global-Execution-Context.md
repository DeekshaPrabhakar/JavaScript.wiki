In JavaScript, code always runs in an execution context.

Base execution context is the global execution context.

Global is code that is not inside a function.

## Global Execution Context
JavaScript engine creates 2 things for you & decides what its value should be.
- **global object**
- and a special variable called **"this"**

In browser environment, global execution context's
- **global** object is the "**window**" object
- **this** points to the same "**window**" object at global level

If variables and functions are not inside a function, they are in global scope and are attached to the global object.