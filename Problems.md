## BSTIterator (Medium)
```javascript
var BSTIterator = function (root) {
    this.queue = new Queue();

    let tempStack = new Stack();

    let curr = root;

    while (curr != null || !tempStack.isEmpty()) {
        if (curr != null) {
            tempStack.push(curr);
            curr = curr.left;
        }
        else {
            curr = tempStack.pop();
            this.queue.add(curr.val);
            curr = curr.right;
        }
    }
};


BSTIterator.prototype.hasNext = function () {
    return !this.queue.isEmpty();
};

BSTIterator.prototype.next = function () {
    return this.queue.remove();
};

function TreeNode(val) {
    this.val = val;
    this.left = this.right = null;
}

function Stack() {
    this.top = null;
}

function StackNode(data){
    this.data = data;
    this.next = null;
}

Stack.prototype.push = function (item) {
    let t = new StackNode(item);
    t.next = this.top;
    this.top = t;
}

Stack.prototype.pop = function () {
    if (this.top == null) {
        throw Error("Pop Failed. Stack is empty");
    }
    
    let item = this.top.data;
    this.top = this.top.next;
    return item;
}

Stack.prototype.peek = function () {
    if (this.top == null) {
        throw Error("Peek Failed. Stack is empty");
    }
    return this.top.data;
}

Stack.prototype.isEmpty = function () {
    return this.top === null;
}


function Queue() {
    this.first = null;
    this.last = null;
}

function QueueNode(data){
    this.data = data;
    this.next = null;
}

Queue.prototype.add = function (item) {
    let t = new QueueNode(item);
    if(this.last != null){
        this.last.next = t;
    }
    this.last = t;

    if(this.first == null){
        this.first = this.last;
    }
}

Queue.prototype.remove = function () {
    if (this.first == null) {
        throw Error("Remove Failed. Queue is empty");
    }
    
    let data = this.first.data;
    this.first = this.first.next;
    if(this.first == null){
        this.last = null;
    }
    return data;
}

Queue.prototype.peek = function () {
    if (this.first == null) {
        throw Error("Peek Failed. Queue is empty");
    }
    return this.first.data;
}

Queue.prototype.isEmpty = function () {
    return this.first === null;
}
```

##  dailyTemperatures(Medium)
```javascript

var dailyTemperatures = function (temperatures) {
    let output = [];
    for (let i = 0; i < temperatures.length; i++) {
        let temperature = temperatures[i];
        let nextWarmerIndex = findNextWarmIndex(temperatures, i + 1, temperature);
        if (nextWarmerIndex == -1) {
            output.push(0);
        }
        else {
            output.push(nextWarmerIndex - i);
        }
    }
    return output;
};
```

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