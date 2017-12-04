# Dynamic typing
Engine figures out the data type during execution.

JavaScript is dynamically typed. There is no keyword to tell the engine what you intend to hold. You can hold boolean, string or numeric type. It figures out on the fly.

## Primitive type
is something that holds a single value that is not an object

# Six primitive data types
The type of data you can store in a variable

+ **undefined**
    - code has never set the value. Used by engine to describe lack of existence
+ **null**
    - you can use to describe lack of existence.
+ **boolean**
    - true or false
+ **number**
    - floating point (always have decimals)
+ **string**
    - "" or '' can be used to describe strings
+ **symbol** (ECMAScript 2015/ ES 6)  

And one reference data type: 
+ **object**

## Primitive vs Reference Type

### Primitive Type:
+ Are value types i.e., value stored directly on the variable
+ Data is stored on stack
+ Are values and do not have properties or methods 
+ Immutable : data cannot be changed

### Reference Type:
+ Value stored  as reference i.e in the variable location is a pointer to a memory location where value is stored.
+ Objects stored on heap
+ Can have properties and/or methods
+ Property can be another object or a primitive
+ Mutable : data can be changed

## Mutable vs Immutable

### Immutable : data cannot be changed

````javascript
var school = “Harvard”;
var mySchool = school;
school  =  “Stanford”;
console.log(mySchool);// “Harvard”
console.log(school):// ”Stanford”
````
### Mutable : data can be changed

````javascript
var school = {name: “Harvard”};
var mySchool = school;
school.name  =  “Stanford”;
console.log(mySchool);// “Stanford”
console.log(school):// ”Stanford”
````

### Number Representation

**Octal Numbers**
starts with 0
````javascript
var oct = 0377;
````

**Hexadecimal Numbers**
starts with 0x
````javascript
var hex = 0xff;
````

**Exponents**

````javascript
var exp = 1e1; //10
var exp1 = 1e+1;//10
var exp2 = 1e-1;//0.1
````

### Special values
Infinity, -Infinity, NaN
````javascript
var pos = Infinity;
var neg = -Infinity;
var i = NaN;
````

### undefined vs null   

undefined - Undeclared or uninitialized variable. Cannot be assigned in code.   
null - typeof null is "object". Can be assigned in code.

### Logical operator precedence

    1) ! - NOT
    2) && - AND
    3) || - OR

#### Truthy vs Falsy
When a non-boolean value is coerced, it will become true or false.

Except the seven below, all other values are truthy
- "" (Empty string)
- null
- undefined
- 0
- -0
- NaN
- false

## Coercion
Converting a value from one type to another.

#### Equality and Non-Equality Operators 

**== vs === and != vs !==**

== and != Type coercion is done before comparison

````javascript
8 == '8';// true
8 != '8';// false
````

=== and !== Comparison is done without type coercion 

````javascript
8 === '8';// return false since '8' is of type string and 8 is of type number
8 !== '8';// true
````

Operators are functions.

## Default values

```javascript
var name;
var greetName = name || "Deeksha"; //name is undefined, so Deeksha will be set as the default value
```

