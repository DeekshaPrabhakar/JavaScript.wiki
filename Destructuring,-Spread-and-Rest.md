Previously extracting data from arrays and objects was like

```javascript
//Array
const iPhoneVersions = [5,6,7,8,10];

const iPhone5 = iPhoneVersions[0];
const iPhone6 = iPhoneVersions[1];
const iPhone7 = iPhoneVersions[2];
const iPhone8 = iPhoneVersions[3];
const iPhone10 = iPhoneVersions[4];

//Object
const iPhone = {
   version: '5s',
   price: 499,
   memory: "32GB"
}

const version = iPhone.version;
const price = iPhone.price;
const memory = iPhone.memory;
```

These work but they can be accomplished with less and easy to understand code.

# Destructuring
Allows you to specify the data you want to extract from an array or object on the left side of assignment.

For arrays we use **[ ]** brackets for destructuring.

```javascript
const iPhoneVersions = [5,6,7,8,10];
const [iPhone5, iPhone6, iPhone7, iPhone8, iPhone10] = iPhoneVersions;
console.log(iPhone5, iPhone6, iPhone7, iPhone8, iPhone10);
```

We can also ignore values when destructuring arrays like
```javascript
const iPhoneVersions = [5,6,7,8,10];
const [iPhone5, , , , iPhone10] = iPhoneVersions;
console.log(iPhone5, iPhone10); // logs 5 10
```

For objects we use **{ }** brackets for destructuring. You can extract only properties which you need. Property name should match variable name.

```javascript
const iPhone = {
   version: '5s',
   price: 499,
   memory: "32GB"
}

const {version,price,memory} = iPhone;
console.log(version,price,memory);// logs 5s 499 32GB
console.log(version);//logs 5s
```

# Spread Operator
gives ability to spread or expand iterable objects into multiple elements. It's written as three consecutive dots.

```javascript
const arr = [1,2,3];
console.log(...arr);//would print 1 2 3
```

## Combining arrays with concat operator

```javascript
const iOSBefore = [4, 5, 6, 7];
const iOSAfter = [8, 9, 10, 11];
const iOSVersions = iOSBefore.concat(iOSAfter);
```

Using the spread operator we can do

```javascript
const iOSBefore = [4, 5, 6, 7];
const iOSAfter = [8, 9, 10, 11];
const iOSVersions = [...iOSBefore, ...iOSAfter];
```
# Rest parameter

is used to bundle back elements into an array.

```javascript
const items = [ "iPad", "Macbook Pro", "iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
const [tablet, laptop, ...cellPhones] = items;
console.log(cellPhones);// will log ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"]
```
