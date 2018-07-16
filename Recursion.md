Recursion: describe something in-terms of itself

Involves 2 cases:
* base case: stop case, stop calling yourself
* recursive: a more complex occurrence of the problem that cannot be directly answered but can instead by described in terms of smaller occurrences of the same problem

**Key idea:** In recursive piece of code, you handle a small part of the overall task yourself,  then make a recursive call to handle the rest

Ask yourself, "How is this task self-similar" or "How can I describe this algorithm in terms of a smaller or simpler version of itself?"

when you call yourself, you DO NOT go back to the top, you just spawn a new copy of the function which is on top of the stack

## factorial

```javascript
function factorial(n) {
    //base case
    if (n == 1 || n == 0) {
        return 1;
    }
    else {
        return n * factorial(n - 1);
    }
}
```

## isPalindrome

```javascript
function isPalindrome(str) {
    //how something is self-similar // unit of work that I will do is compare last and first character and then the next worker will look at second and second last

    //base case
    if (str.length <= 1) {
        return true;
    }

    let first = str[0];
    let last = str[str.length - 1];
    let middle = str.substring(1, str.length - 1);

    if (first == last && isPalindrome(middle)) {
        return true;
    }
    else {
        return false;
    }
}
```

## power

```javascript
function power(base, exponent) {

    if (exponent < 0) {
        throw Error("Do not pass negative values");
    }
    else if (exponent == 0) {//base case
        return 1;
    }
    else {
        //recursive case
        return base * power(base, exponent - 1);
    }
}
```

## printBinary

```javascript
//recursive no loops 43 = 101011
function printBinary(n) {

    if (n < 0) {
        console.log("-");
        printBinary(-n)
    }
    if (n <= 1) {//base case
        console.log(n);
    }
    else {//recursive case
        //unit of work? you do - one binary digit / i will print one digit, next call will do the rest
        //easier to grab last digit using %
        //so let next call do all  but one but
        // i will handle the last bit

        let lastDigit = n % 2;
        let restOftheDigits = parseInt(n / 2);
        printBinary(restOftheDigits);
        console.log(lastDigit);
    }
}
```

## reverseLines

```javascript
/*
Roses are red
violets are blue
all my base
belongs to you
*/

function reverseLines(arr) {
    if (arr.length == 0) {

    }
    //base case
    if (arr.length == 1) {
        console.log(arr[0]);
    }
    else {
        let firstLine = arr[0];
        arr.splice(0, 1);
        reverseLines(arr);
        console.log(firstLine);
    }
}
```


## crawlDirectory

```javascript

function crawlDirectory(filename, indent) {

    if (Array.isArray(filename)) {
        //directory
        let directory = filename;
        for (let file of directory) {
            if (Array.isArray(file)) {
                crawlDirectory(file, indent + indent);
            }
            else {
                console.log(indent + file);
            }
        }
    }
    else {//file
        console.log(filename);
    }
}
/*
- Home
- Pictures
 - Napa
 - Vegas
- Documents
 - CS 106A
     - Mehran Sahami
 - CS 106B
     - Marty Stepp
["Home", ["Pictures",["Napa", "Vegas"]], ["Documents", [["CS 106A",["Mehran Sahami"], ["CS 106B",["Marty Stepp"]]]]]]
 */
```

## towersOfHanoi

```javascript
function towersOfHanoi(noOfDiscs, startPeg, endPeg) {
    moveDisc(noOfDiscs, startPeg, endPeg)
}
//                 5              1    3
function moveDisc(noOfDiscs, startPeg, endPeg) {
    //base case
    if (noOfDiscs == 0) {
        //do nothing
    }
    else {
        let thirdPeg = thirdPegNumber(startPeg, endPeg);

        moveDisc(noOfDiscs - 1, startPeg, thirdPeg);
        console.log(startPeg + " ->" + endPeg);//move disc from start to end
        moveDisc(noOfDiscs - 1, thirdPeg, endPeg);
    }
}

function thirdPegNumber(peg1, peg2) {
    if (peg1 == 1) {
        if (peg2 == 2) {
            return 3;
        }
        else {
            return 2;
        }
    }
    else if (peg1 == 2) {
        if (peg2 == 1) {
            return 3;
        }
        else {
            return 1;
        }
    }
    else if (peg1 == 3) {
        if (peg2 == 1) {
            return 2;
        }
        else {
            return 1;
        }
    }
}

/*
    cant put big on top of small disc
    if I had one function that would move 4, how would i move 5 using 4
    4 -> 2
    5 -> 3
    4 -> 3
*/
```

## cantorSet

```javascript
function cantorSet(x, y, length, level) {

    //base case //level 0 nothing //level 1 most easy to do
    if (level == 1) {
        drawline(x, y, x + length, y);
        // drawline(x, y+1, x+length, y+1);//make it bold not needed call
    }
    else {
        //I will handle the first level, recursion magic will handle the rest
        drawline(x, y, x + length, y);
        // drawline(x, y+1, x+length, y+1);//make it bold
        cantorSet(x, y + 20, length / 3, level - 1);//left //20below for next guy
        cantorSet(x + 2 * length / 3, y + 20, length / 3, level - 1);//right
    }
    //draws all left before the right
}

function drawline(x1, y1, x2, y2) {
    var c = document.getElementById("myCanvas");
    var ctx = c.getContext("2d");
    ctx.beginPath();
    ctx.moveTo(x1, y1);
    ctx.lineTo(x2, y2);
    ctx.stroke();
}
```
