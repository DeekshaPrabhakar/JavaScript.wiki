is a mechanism of looping through data.

ES 6 has 2 news things:
- **Iterable protocol** allows JavaScript objects to define or customize their iteration behavior.
- **for-of loop** iterates over iterable objects (i.e., an object that has implemented the new iterable interface)

# for-of loop
is the recent addition and combines the strength of its siblings for loop and for-in loop to loop over any type of data that is iterable.

By default String, Array, Sets and Maps are iterable. Objects are not iterable by default.

Let's look at the weaknesses of for and for-in loop.

## for loop

Downside is having to keep track of the counter and exit condition. While for loop is useful when looping through arrays, not all data is structured like an array. So for loop is not always an option.

```javascript
const phones = ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
for(let i = 0; i < phones.length; i++){
    console.log(phones[i];
}
```

## for-in loop
improves the weakness of counter and exit condition but we still have to use index to access the element.

```javascript
const phones = ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
for(var phoneIndex in phones){
    console.log(phones[phoneIndex];
}
```

Also since for-in loop, iterates over all enumerable properties, if Array's prototype had any properties those would appear as well like

```javascript

Array.prototype.versions = function(){
   for (let i = 0; i < this.length; i++) {
    this[i] = this[i].split(' ')[1];
  }
};

const phones = ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
for(var phoneIndex in phones){
    console.log(phones[phoneIndex]);
}

/* would print
iPhone 5
iPhone SE
iPhone 6
iPhone 7
iPhone 8
iPhone X
ƒ (){
   for (let i = 0; i < this.length; i++) {
    this[i] = this[i].split(' ')[1];
  }
}
*/
```
It's printing properties. Yuckk!

## for-of loop

```javascript
const phones = ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
for(const phone of phones){
    console.log(phone);
}
```

You can stop or break of the loop.

```javascript
const phones = ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
for(const phone of phones){
    if(phone == "iPhone SE"){
        continue;
    }
    console.log(phone);
}
/* would print
iPhone 5
iPhone 6
iPhone 7
iPhone 8
iPhone X
*/
```

Also you don't need to worry about adding properties as the for..of loop only iterated over the values.

```javascript
Array.prototype.versions = function(){
   for (let i = 0; i < this.length; i++) {
    this[i] = this[i].split(' ')[1];
  }
};

const phones = ["iPhone 5", "iPhone SE", "iPhone 6", "iPhone 7", "iPhone 8", "iPhone X"];
for(var phoneIndex in phones){
    console.log(phones[phoneIndex]);
}

/* would print
iPhone 5
iPhone SE
iPhone 6
iPhone 7
iPhone 8
iPhone X
*/
```

Another for..of loop example

```javascript
const days = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
for(const day of days){
    console.log(day.charAt(0).toUpperCase() + day.slice(1));
}
```