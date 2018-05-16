When a function takes an object as its input and augments that object with some properties or functionality, that function is called a decorator function or it is using a decorator pattern.

```javascript
var Phone = function(obj, version){
   obj.version = version;   
   return obj;
}

let iPhone5 = new Phone({}, "5");
iPhone5.version;//logs 5

let iPhone6 = new Phone({}, "6");
iPhone6.version;//logs 6
```

Now let's add a method "greet" to the Phone constructor.

```javascript
var Phone = function(obj, version){
   obj.version = version;
   obj.greet = function(){
       console.log(`Hello, I'm version ${this.version}`);
   }
   return obj;
}

let iPhone5 = new Phone({}, "5");
iPhone5.greet();//Hello, I'm version 5

let iPhone6 = new Phone({}, "6");
iPhone6.greet();//Hello, I'm version 6
```

This looks concise and contained but a new greet method is being generated for each instantiation. So there will be many copies of the greet method. 
```javascript
var Phone = function(obj, version){
   obj.version = version;
   obj.greet = function(){
       console.log(`Hello, I'm version ${this.version}`);
   }
   return obj;
}

let iPhone5 = new Phone({}, "5");
let iPhone6 = new Phone({}, "6");
iPhone5.greet === iPhone6.greet;//returns false
```
This is waste of memory and we don't want to do it this way.

But one advantage is every time a object is instantiated, a new closure scope is created and therefore we can replace the "this" variable in the greet method with "obj" variable since it will always point to the respective obj that created it.
```javascript
var Phone = function(obj, version){
   obj.version = version;
   obj.greet = function(){
       console.log(`Hello, I'm version ${obj.version}`);
   }
   return obj;
}
```

Generally we use object decorator pattern to add more functionality to an already existing object with functionality than an empty object.
