# let and const background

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

# Template Literals Background

Previously strings were concatenated using the string concatenation operator (+)

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let name = firstName + " " + lastName;
```

This works but gets complicated for multi-line strings.

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let favQuote = "You can't connect the dots looking forward; you can only connect them looking backwards." + "\n" +
"So you have to trust that the dots will somehow connect in your future." + "\n" +
"You have to trust in something - your gut, destiny, life, karma, whatever." + "\n" +
"This approach has never let me down, and it has made all the difference in my life." + "\n" + 
"- " + firstName + " " + lastName;
```

# Template Literals
Are string literals which include embedded expressions.

Denoted with backticks(``) instead of single or double quotes, template literals can hold placeholders represented as ${expression}.

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let msg = `${firstName} ${lastName} was awesome!`;
```

For multi line quotes:

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let favQuote = `You can't connect the dots looking forward; you can only connect them looking backwards.
So you have to trust that the dots will somehow connect in your future.
You have to trust in something - your gut, destiny, life, karma, whatever.
This approach has never let me down, and it has made all the difference in my life.
- ${firstName} ${lastName}`;
```