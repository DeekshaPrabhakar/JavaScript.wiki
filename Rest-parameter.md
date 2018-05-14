is used to bundle back elements into an array.

```javascript
const items = [ "iPad", "Macbook Pro", "iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
const [tablet, laptop, ...cellPhones] = items;
console.log(cellPhones);// will log ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"]
```