Whenever a function is invoked/run a new execution context is created. 

Behaves differently in strict and non-strict mode.

Each execution context has
- an internal environment where all variables created inside that function lives
- a reference to its outer environment which makes scope chain possible
- "**this**" variable which the javascript engine gives us without us having to declare, invoke or create it

The value of "**this**" depends on where the function is and how it is invoked.

#### Case 1
When a function is created using a function expression or function statement, the value of this points to the global object
```javascript
function hello(){
   console.log(this); //global window object
}
hello();

var hi = function(){
    console.log(this);//global window object
}
hi();
```

#### Case 2
When its a method on an object, "**this**" becomes the object which contains the method.

```javascript
var greet = {
    text: "hello",
    inEnglish: function(){// isEnglish variable has an anonymous function attached to it
        console.log(this);// points to greet object
        this.text = "hi";
    }
};
greet.inEnglish();
```

Here "this" can be useful to access other properties (text) and methods on the same object that a particular method (inEnglish) lives on.

#### Case 3
When we have internal functions there is an issue.

```javascript
var greet = {
    text: "hello",
    inEnglish: function(){// isEnglish variable has an anonymous function attached to it
        console.log(this);// points to greet object
        var setGreeting = function(greeting) {
           this.text = greeting;
        }
        setGreeting("Hi, how are you");
        console.log(this);// points to the same greet object, the text remains unchanged
    }
};
greet.inEnglish();
```

We would expect the setGreeting method would change the text property of the object in which it lives on here it is "greet" but instead "this" points to the global object. So JavaScript engine adds text to the global object. Many people believe the way JavaScript engine handles this case is wrong. 

A workaround will be to save the reference to another variable like "self" and use it in all places where you would use this, so you can be sure its pointing to the correct object

```javascript
var greet = {
    text: "hello",
    inEnglish: function(){// isEnglish variable has an anonymous function attached to it
        var self = this;
        console.log(self);// points to greet object
        var setGreeting = function(greeting) {
           self.text = greeting;//scope chain is used to resolve the value of self here
        }
        setGreeting("Hi, how are you");
        console.log(self);// points to the same greet object, the text remains unchanged
    }
};
greet.inEnglish();
```
