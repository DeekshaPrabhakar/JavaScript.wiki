ES 6 is all about removing unnecessary repetition.

Previously we would create an object like

```javascript
const version = "5s";
const price = 499;
const memory = "32GB";

let iPhone = {
   version: version,
   price: price,
   memory: memory,
   iAm: function(){
      return `I am iPhone ${this.version} with ${this.memory} memory and priced at ${this.price}`;
   }
}
```

With ES6, if variable names are same as property names we can do

```javascript
const version = "5s";
const price = 499;
const memory = "32GB";

let iPhone = { version, price, memory };
console.log(iPhone)
```

For functions the shorthand doesn't require the keyword function.

```javascript
const version = "5s";
const price = 499;
const memory = "32GB";

let iPhone = { 
   version, 
   price, 
   memory,
   iAm(){
      return `I am iPhone ${this.version} with ${this.memory} memory and priced at ${this.price}`;
   } 
};
iPhone.iAm();
```