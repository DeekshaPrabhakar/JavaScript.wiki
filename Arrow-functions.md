Are similar to regular function but syntactically different.

## Regular functions

```javascript
const phones = ["IPhone 5", "IPhone SE", "IPhone 6", "IPhone 7", "IPhone 8", "IPhone X"];
const correctNames = phones.map(function(name) {
    return name.charAt(0).toLowerCase() + name.slice(1);
});
console.log(correctNames);// prints ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"]
```

## Arrow functions

To change this to arrow function
- remove "function" keyword
- remove "return" keyword
- remove parentheses
- remove curly braces
- remove semi colon
- add arrow (=>) between parameter list and the function body

```javascript
const phones = ["IPhone 5", "IPhone SE", "IPhone 6", "IPhone 7", "IPhone 8", "IPhone X"];
const correctNames = phones.map(
   name => name.charAt(0).toLowerCase() + name.slice(1)
);

console.log(correctNames);// prints ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"]
```

Regular functions can be either **function declarations** or **function expressions**, however arrow functions are always **expressions** and are actually called arrow function expressions

Arrow functions since they are expressions can be stored in a variable. Parentheses are required in arrow functions when there is more than one parameter.

```javascript
const greeting = () => console.log("Hi");

const greetPerson = name => console.log(`Hi ${name}`);

const greetPersonTimeOfDay = (name, day) => console.log(`Hi ${name}! Good ${day}`);

```

## Concise and block body syntax

If there is only one line of code in the function body, then we can skip the return keyword and curly braces. This is called concise body syntax. Since there is only one line of expression, the concise body syntax automatically returns the result of the expression.

```javascript
const greeting = () => console.log("Hi");
```

If there is more than one line of code in the function body then we use block body syntax

```javascript
const phones = ["IPhone 5", "IPhone SE", "IPhone 6", "IPhone 7", "IPhone 8", "IPhone X"];
const correctNames = phones.map(name => {
    name = name.charAt(0).toLowerCase() + name.slice(1);
    return `Apple's ${name}`;
});

console.log(correctNames);// prints ["Apple's iPhone 5", "Apple's iPhone SE", "Apple's iPhone 6", "Apple's iPhone 7", "Apple's iPhone 8", "Apple's iPhone X"]
```

There's a gotcha with the "this" keyword and arrow functions which might not let us use arrow functions in all cases and also because arrow functions is only for expressions not function declaration.