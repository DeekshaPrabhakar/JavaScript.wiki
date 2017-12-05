are a collection of name value pairs. The value can be another set of name value pairs.

An object can have properties and methods.

## Accessing properties and methods

Properties and methods can be accessed using two operators:
- computed member access operator  **[ ]**
- member access operator (dot notation)  **.**

Computed member access operator can be helpful when the **property names are dynamic**.

```javascript
var person = new Object();
person.firstName = "Deeksha";
person.lastName = "Prabhakar";

var firstNameProperty = "firstName";
console.log(person[firstNameProperty]);
console.log(" ");
console.log(person.lastName);
```

Trying to access an object's attribute that does not exist returns undefined.

## Creating objects

### Object literal syntax
{} - is the shorthand for creating a new object

```javascript
var person = {};//creating new object

var iPhone = {
    version: "5",
    color: "black",//property
    ring: function(){//method
        alert("Tring Tring, Tring Tring");
    }
};

//instead of 

var person = new Object();// creating new object

var iPhone = new Object();
iPhone.version = "5";
iPhone.color = "black";
iPhone.ring = function(){
    alert("Tring Tring, Tring Tring");
};
```
Objects can be passed to function as arguments and can be created on the fly.
```javascript
var personD = { 
   firstName: "Deeksha", 
   lastName: "Prabhakar" 
};

function greet(person){
   console.log("Hi " + person.firstName);
}
greet(personD);

//or

greet({ 
   firstName: "Deeksha", 
   lastName: "Prabhakar" 
});

```


"Constructor" method
```javascript
var iPhone = function(){
    this.version = "5";
    this.color = "black";
    this.siri = function(){
        alert("Hello, how can I help you");
    };
};
```
