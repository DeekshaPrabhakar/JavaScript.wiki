Previously we would use var which was either scoped globally or locally to the entire function. Due to hoisting, the variables declared using var could cause issues.

```javascript
function getWeather(isCold){
    if(isCold){
       var cold = "It's freezing";
    }
    else {
       var warm = "It's warm";
       console.log(cold);//undefined
    }
}
```
Due to hoisting, when we log `cold`, we get undefined instead of "Reference Error: cold is not defined"

# let and const

Now there are 2 new ways to declare variables in JS: **let** and **const** which overcome the issue of hoisting.

`let` and `const` are scoped to the **block**{ }, not to the function.

```javascript
function getWeather(isCold){
    if(isCold){
       let cold = "It's freezing";
    }
    else {
       let warm = "It's warm";
       console.log(cold);//Reference error which is correct
    }
}
```

During creation phase variable is still created in memory and set to undefined. However you are not allowed to use it until the line of code in run where variable is declared.

```javascript
console.log(name);// will give error. If it was var it would give undefined
if(true) {
   console.log(name);//error since its not run, its in memory but engine will not allow it
   let name = "Deeksha";
}
```

# let
Is used when we want to reassign values to the declared variable. Cannot be redeclared in the same scope but can be reassigned.

```javascript
let greeting = "Good morning";
      let now = new Date().getHours();
      if(now >= 12 & now < 17){
          greeting = "Good afternoon";
      }
      else if(now >= 17) {
          greeting = "Good evening";
      }
```

# const
Is used when you know the value will not change. Cannot be redeclared and reassigned in the same scope.

```javascript
const pi = 3.14;
```

