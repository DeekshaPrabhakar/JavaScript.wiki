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