is a collection of objects.

## Creation

```javascript
var arr = new Array(1,2,3);
   //or
var arr = [1,2,3];//array literal syntax
```

## Access
Arrays use zero based index.
```javascript
var arr = [1,2,3];
console.log(arr[0]);//1
```

JavaScript is dynamically typed so we can have different types in an array. JavaScript figures out the type during runtime.
```javascript
var arr = [
   1,
   false,
   {
       firstName: "Deeksha",
       lastName: "Prabhakar"
   },
   function(){
      var greeting = "Hello";
   },
   "awesome"
];
console.log(arr);
console.log(arr[2].firstName);
```

So a JavaScript array is a collections of anything.

Add items to an array
```javascript
var arr = [];
arr.push("1");
```
Remove items from an array
```javascript
var arr = [1,2,3,4,5];
var index = arr.indexOf("4");
var removedArr = arr.splice(index,1);
```

Reverse an array
```javascript
let array1 = ['one', 'two', 'three'];
let reversed = array1.reverse(); 
```
