##  judgeCircle(Easy)
```javascript
//"UD" - true, "LL" - false
var judgeCircle = function (moves) {
    //even number of left to right, Up - down
    let map = new Map();
    for (let move of moves) {
        if (map.has(move)) {
            let count = map.get(move) + 1;
            map.set(move, count);
        }
        else {
            map.set(move, 1);
        }
    }

    let upCount = map.has("U") ? map.get("U") : 0;
    let downCount = map.has("D") ? map.get("D") : 0;
    let leftCount = map.has("L") ? map.get("L") : 0;
    let rightCount = map.has("R") ? map.get("R") : 0;

    return (leftCount == rightCount && upCount == downCount);
};
```


## findDisappearedNumbers (Easy)
```javascript
var findDisappearedNumbers = function (nums) {
    let set = new Set(nums);
    let output = [];

    for (let i = 1; i <= nums.length; i++) {
        if (!set.has(i)) {
            output.push(i);
        }
    }

    return output;
};
```


## islandPerimeter (Easy)
```javascript
var islandPerimeter = function (grid) {
    let perimeter = 0;
    let rows = grid.length;
    let cols = grid[0].length;
    for (let row = 0; row < rows; row++) {
        for (let col = 0; col < cols; col++) {
            if (grid[row][col] == 1) {
                let neighbours = determineCellNeighbors(grid, row, col);
                perimeter += 4 - neighbours;
            }
        }
    }
    return perimeter;
};

function determineCellNeighbors(grid, row, col) {
    let count = 0;
    let rows = grid.length;
    let cols = grid[0].length;

    //top
    if (row - 1 >= 0 && grid[row - 1][col] == 1) {
        count++;
    }

    //right
    if (col + 1 < cols && grid[row][col + 1] == 1) {
        count++;
    }

    //bottom
    if (row + 1 < rows && grid[row + 1][col] == 1) {
        count++;
    }

    //left
    if (col - 1 >= 0 && grid[row][col - 1] == 1) {
        count++;
    }
    return count;
}
```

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