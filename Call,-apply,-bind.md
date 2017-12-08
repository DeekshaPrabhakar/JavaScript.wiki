When the execution context is created, the javascript engine creates a `this` variable and sets it. It'll be useful if we can control what `this` variable ends up being.

Function is a special type of object and all functions in JavaScript have access to some methods and properties. `call`, `apply` and `bind` are methods available on functions. 

```javascript
var phone = {
    model: "5s",
    whatModel: function(){
         var iam = "I am " + this.model;
         return iam;
    }
}

var logPhoneModel = function (phone1, phone2){
    console.log(this.whatModel());
}
logPhoneModel();// gives this.whatModel is not a function
```

We cannot access `whatModel` function in `logPhoneModel` because `logPhoneModel` is not a method on the `phone` object.

Here we can use **bind** which creates a copy and you can say what the `this` variable is.

```javascript
var phone = {
    model: "5s",
    price: 499,
    whatModel: function(){
         var iam = "I am " + this.model;
         return iam;
    }
}

var logPhoneModel = function (phone1, phone2){
    console.log(this.whatModel());
}
var newphone = logPhoneModel.bind(phone);
newphone();
```

# bind
The bind() method creates a copy of the function that it's called on and whatever object is passed to the bind method will be the what this variable points to by reference.

Also arguments can be passed preceding the this value, which will be passed to the new function.

```javascript
var phone = {
    model: "5s",
    price: 499,
    whatModel: function(){
         var iam = "I am " + this.model;
         return iam;
    }
}

var logPhoneModel = function (phone1, phone2){
    console.log(this.whatModel());//I am 5s
    console.log("Args: " + phone1 + " " + phone2);//Deeksha's Phone undefined
}
var newphone = logPhoneModel.bind(phone, "Deeksha's Phone");
newphone();
```

# call
Instead of invoking a function like `()` we can use `call` which also lets you decide what then `this` variable will be. 
Unlike `bind` method which creates a copy, `call` just assigns `this` variable to the object passed in and executes it. You can also pass arguments.

```javascript
var phone = {
    model: "5s",
    price: 499,
    whatModel: function(){
         var iam = "I am " + this.model;
         return iam;
    }
}

var logPhoneModel = function (phone1, phone2){
    console.log(this.whatModel());//I am 5s
    console.log("Args: " + phone1 + " " + phone2);//Deeksha's Phone undefined
}
logPhoneModel.call(phone, "Deeksha's Phone");
```

# apply
`apply` does the exact same thing as `call` but the arguments need to be passed as an array.

```javascript
var phone = {
    model: "5s",
    price: 499,
    whatModel: function(){
         var iam = "I am " + this.model;
         return iam;
    }
}

var logPhoneModel = function (phone1, phone2){
    console.log(this.whatModel());//I am 5s
    console.log("Args: " + phone1 + " " + phone2);//Deeksha's Phone undefined
}
logPhoneModel.apply(phone, ["Deeksha's Phone"]);
```

# Uses

## Function borrowing
Grab methods from other objects and use them as long as you have similar property names so that the method works.

```javascript
var applewatch = {
    model: "3",
    price: 299
}

phone.whatModel.apply(applewatch);
```

I want to use `whatModel` function of `phone` object on my `applewatch` object, so I borrowed the function.

## Function currying
Creating a copy of a function but with some preset parameters. This has to do with the bind method which creates a copy.

