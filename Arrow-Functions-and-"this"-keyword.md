In regular functions, "this" keyword's value is dependent on how the function is called.

In arrow functions, "this" keyword's value is dependent on where it's located in the code.

## "this" in regular functions

"this" keyword is covered more [here](https://github.com/DeekshaPrabhakar/JavaScript/wiki/%22this%22-keyword).

Case 1: A new object

```javascript
const fudge = new Icecream('Chocolate');
```
Here the value of "this" inside the Icecream constructor function is a new object because its called with the "new" keyword.
