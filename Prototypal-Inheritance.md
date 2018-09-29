# Inheritance
One object gets access to the properties and methods of another object. JavaScript uses prototypal inheritance

## Prototype chain
All objects in JavaScript have a prototype (__proto__) property. It's a lookup to access the variables/methods. If you try to access a property on an object, first the javascript engine tries to get it from the current object, if it's unavailable it goes to the object's prototype property which has a reference to another object and then try to find it in that object and goes on up the chain until the variable/method is found.

## Prototypal Inheritance
All objects, functions and array have a built in object which acts as the base object which have properties and methods on them like
- object : has toString()
- function: has call, apply, bind
- array: has push, pop, length etc.

And when a new instance is created, the built in object is set as the prototype of the new variable and hence all builtin methods and properties are available. The built in object's prototype is Object. **The base object in JavaScript is Object.**

`hasOwnProperty`

## Building Objects

Apart from using the object literal syntax to build objects, there are other ways that can be used, especially with setting the prototype.

### Function constructors and keyword new

```javascript
function phone(){
   this.model = "5s";
   this.price = "499";
}

var myphone = new phone();
console.log(myphone);
```

`new` keyword is an operator, it creates an empty object and then invokes the function. The execution context creates this variable, and using `new` will make the `this` point to that new empty object.

As long as nothing is returned from the function, javascript engine assigns properties to this new empty object and returns the new object created.

This below code will mess up the engine's object creation process and return an object with just greet property.

```javascript
function phone(){
   this.model = "5s";
   this.price = "499";
   return {
      greet: "I'm Siri"
   }
}

var myphone = new phone();
console.log(myphone);
```

You can use constructor as normal functions and pass parameters

```javascript
function phone(version, price){
   this.model = version;
   this.price = price;
}

var iPhone5 = new phone("5", 499);
console.log(iPhone5);

var iPhone8 = new phone("8", 999);
console.log(iPhone8);
```

## Function Constructors
A normal function that is used to construct objects.

The `this` variable points to a new empty object and that object is returned from the function automatically when the function finishes execution.

How to set the prototype?

When you use function constructor, the prototype is already set.

All functions in JavaScript has prototype property pointing to an empty object and is never used. But as soon as you use the new operator to invoke your function, the prototype property is used. It's a confusing name. Prototype property on a function is not the prototype of the function which is used in inheritance.

It's the prototype of any objects created if you're using the function as function constructor.

```javascript
function Phone(version, price){
   this.model = version;
   this.price = price;
}

Phone.prototype.whatIsTheModel = function(){
   return "I am iPhone " + this.model.
}

var iPhone5 = new Phone("5", 499);
console.log(iPhone5);

var iPhone8 = new Phone("8", 999);
console.log(iPhone8);
```

## Object.create


