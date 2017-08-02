Six primitive data types:
+ number
+ string
+ boolean
+ null
+ undefined
+ symbol (ECMAScript 2015)  

And one reference data type: 
+ object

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

#### Equality and Non-Equality Operators 

**== vs === and != vs !==**

== and != Type conversion is done before comparison

````javascript
8 == '8';// true
8 != '8';// false
````

=== and !== Comparison is done without type conversions 

````javascript
8 === '8';// return false since '8' is of type string and 8 is of type number
8 !== '8';// true
````
