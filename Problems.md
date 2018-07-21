## Anagram Mapping (Easy)
```javascript
var anagramMappings = function (A, B) {

    let map = buildMap(B);
    let output = [];
    for (let el of A) {
        output.push(map.get(el));
    }
    return output;

};

function buildMap(B) {
    let map = new Map();
    for (let i = 0; i < B.length; i++) {
        map.set(B[i], i);
    }

    return map;
}

```

## Plus One (Easy)
```javascript
var plusOne = function (digits) {
    let sum = 0;
    let carry = 1;//plus one
    let output = [];

    for (let i = digits.length - 1; i >= 0; i--) {
        sum = digits[i] + carry;//9%10 = 9 9/10 = 0
        output.push(sum % 10);
        carry = parseInt(sum / 10);
    }
    if (carry == 1) {
        output.push(carry);
    }
    return output.reverse();
};
```

## First Unique (Easy)
```javascript
//assume only lower case
var firstUniqChar = function (s) {
    if (s.length == 0) {
        return -1;
    }

    let table = buildCharFreqTable(s);

    for (let i = 0; i < s.length; i++) {
        if (table[getCharValue(s[i])] == 1) {
            return i;
            // let asciia = "a".charCodeAt(0);
            // let asciiCh = val + asciia;
            // return String.fromCharCode(asciiCh);
        }
    }
    return -1;

};

function buildCharFreqTable(str) {
    let table = new Array(26);//26 alphabets
    table.fill(0);// initial all zero

    for (let ch of str) {
        table[getCharValue(ch)]++;
    }
    return table;
}

function getCharValue(c) {
    let asciia = "a".charCodeAt(0);
    let asciiz = "z".charCodeAt(0);

    let asciiCh = c.charCodeAt(0);

    let val = asciiCh - asciia;
    return val;
}
```

## TinyURL (Medium)

```javascript
function RunLeetcodeMedium() {
    // let longUrl = "https://leetcode.com/problems/design-tinyurl";
    // let key = encode(longUrl);
    // console.log("short for " + longUrl + " is " + key);

    // let keyback = decode(key);
    // console.log("long url for key " + key + " is " + keyback);
}


let map = new Map();
let shortURLLength = 6;
let alphabet = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
var encode = function (longUrl) {
    let key = randomGenerator();
    while(map.has(key)){
        key = randomGenerator();
    }
    map.set(key, longUrl);
    return "http://tinyurl.com/" + key;
};

var decode = function (shortUrl) {
    return map.get(shortUrl.replace("http://tinyurl.com/",""));
};


function randomGenerator() {
    let shortURL = [];
    for (let i = 0; i < shortURLLength; i++) {
        let random = getRndInteger(0, 62);
        shortURL.push(alphabet[random]);
    }
    return shortURL.join('');
}

function getRndInteger(min, max) {
    return Math.floor(Math.random() * (max - min)) + min;
}

```