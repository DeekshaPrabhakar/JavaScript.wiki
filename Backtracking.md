# Exhaustive Search and Backtracking:

## Exhaustive Search
Check every possible option to check which one is the solution

lots of ways to do it but often implemented recursively

**Applications**
- producing all permutations of a set of values
- enumerating all possible names, passwords etc

Often the search space consists of many decisions, each of which have several available choices

ex: when enumerating all 5-letter strings, each of the 5 letters is a decision and each of those decisions has 26 possible choices

A general **pseudo code algorithm for exhaustive search** is:

Explore (decisions):
- if there are no more decisions to make. Stop
- else let's handle one decision ourselves and the rest by recursion for each available choice C for  this decision:
   - Choose C
   - explore (recurse) remaining decisions that could follow C.

Decision tree


## Backtracking
finding solutin(s) by trying partial solutions and then abandoning them if they are not suitable.
- a "brute force" algorithmic technique tries all paths
- often implemented recursively

Applications
- all permutations
- anagrams, crosswords, word jumbles, 8 queens
- parsing languages
- escaping from a maze
- combinatorics and logic programming


### Backtracking algorithm
Explore(decisions):
- if there are no more decisions to make: stop
- else, let's handle one decision ourselves, and the rest by recursion for each available choice C for this decision:
   - Choose C
   - explore remaining decisions that could follow C
   - Un-choose C (backtrack!)

#### Permutation
```javascript
function permutation(str){
    let chosen  = [];// keep a track of routes that was chosen
    permutationHelper(str, chosen);
}

function permutationHelper(str, chosen){
    //base case
    if(str.length == 0){
        console.log(chosen.join(''));
    }
    else{
        for(let i=0; i< str.length; i++){
            //choose
            let c = str[i];
            chosen.push(c);
            str = str.substring(0,i) + str.substring(i+1);//erase one character at i

            //explore
           
            permutationHelper(str, chosen);

            //unchoose put back
            str = str.substring(0, i) + c + str.substring(i);
            chosen.pop();
        }
    }
}
```


#### Dice Roll
```javascript
//print all combinations 
function diceRoll(dice){
    let chosen  = [];// keep a track of routes that was chosen
    diceRollHelper(dice, chosen);
}


function diceRollHelper(dice, chosen){
    if(dice == 0){//left to choose
        console.log(chosen);
    }
    else {//still need to roll more decisions
        
        for(let i=1; i<=6; i++){
            //choose i

            chosen.push(i);
            diceRollHelper(dice-1,chosen);
            chosen.pop();

        }

    }    
}
```


#### Dice Sum
```javascript
var count = 0;
//backtracking
function diceSum(dice, desiredSum) {
    diceSumHelper(dice, desiredSum, 0, []);
    console.log(count + " times called");
}

function diceSumHelper(dice, desiredSum, sumSoFar, chosen) {
    //base case means more print all the great work calls did before me
    count++;
    if (dice == 0) {
        //do nothing
        // if(desiredSum == sumSoFar){
            console.log(chosen);
        // }
        
    }
    else {
        //I will handle 1 dies and  then try all possible values to see if they can work

        for (let i = 1; i <= 6; i++) {
            // avoid too big or too small
            if (sumSoFar + i + 1*(dice-1) <= desiredSum && sumSoFar + i + 6*(dice-1) >= desiredSum) {
                //choose i
                chosen.push(i);

                //explore what could follow that
                // explore = recursion
                diceSumHelper(dice - 1, desiredSum, sumSoFar + i, chosen);

                // unchoose i
                let index = chosen.indexOf(i);
                chosen.splice(index, 1);
                // chosen.pop();
            }
        }
    }
}
```


#### Print all binary
```javascript
function printAllBinary(numberOfDigits) {
    printAllBinaryHelper(numberOfDigits, "");
}

function printAllBinaryHelper(numberOfDigits, output) {
    console.log(numberOfDigits + " " + output);
    //base case
    if (numberOfDigits == 0) {
        //do nothing
        console.log(output);
    }
    else {
        //print n -digit
        //  - print 0
        //      - print all n-1 digit binary numbers
        //  - print 1
        //      - print all n-1 digit binary numbers

        printAllBinaryHelper(numberOfDigits - 1, output + "0");
        printAllBinaryHelper(numberOfDigits - 1, output + "1");

    }
}
```


#### Print decimal
```javascript
function printDecimal(digits){
    printDecimalHelper(digits,[]);
}


function printDecimalHelper(digits, chosen){
    if(digits == 0){
        console.log(chosen);
    }
    else{
        for(let i=0; i<=9; i++)
        {
            chosen.push(i);
            printDecimalHelper(digits-1, chosen);
        }
    }
}
```

#### Print Binary
```javascript
function printBinary(digits){
    printBinaryHelper(digits,[]);
}


function printBinaryHelper(digits, chosen){
    if(digits == 0){
        console.log(chosen);
    }
    else{
        chosen.push(0);
        printBinaryHelper(digits-1, chosen);
        chosen.pop();
        chosen.push(1);
         printBinaryHelper(digits-1, chosen);
         chosen.pop();
    }
}
```

#### Sub list (TODO)
```javascript
function sublist(arr){
    let chosen = [];
    sublistHelper(arr, chosen);
}

//decision - is of order who goes first, will they go or not - its inclusion vs exclusion

function sublistHelper(arr, chosen){
    //base case
    if(arr.length == 0){ //nothing to choose
        console.log(chosen);
    }
    else{
        // let first = arr[0];
        // let remaining = arr.splice(1);
        // chosen.push(first);
        // sublistHelper(remaining, chosen);

        // chosen.pop();
        // sublistHelper(remaining, chosen);
        // let index = chosen.indexOf(first);
        // chosen.splice(index, 1);
    }
}

```

#### n Queens (TODO)
```javascript
function solveNQueens(n){
    let board = new Array(n);
    for(let i=0; i<n; i++){
        for(let j=0; j<n; j++){
            board.push(new Array(n).fill(""));
        }
    }
    solveNQueensHelper(n, 0, board);
}

function solveNQueensHelper(n, colStartAt, board){
    //base case
    if(n == 0){
        //finished placing all queens
        return;
    }else {
        //for each row check where to place the queen
    }
}

function isSafe(row, col, board){

}

function upperDiagonalIsClear(queenRow, queenCol, board){
    let row;
    let col;

    
    

}

function lowerDiagonalIsClear(queenRow, queenCol, board){
    for(row = queenRow, col = queenCol; row >=0, col >=0; row--, col--){

    }
}

function rowIsClear(queenRow, queenCol, board){
    for(let col=0; col<queenCol; col++){ //any queen before me in the row
        if(board[queenRow][co] == "Q"){
            return false;
        }
    }
    return true;
}

function place(row,col, board){
    let cellSelector = "#chessboard tr:nth-child(" +  (row + 1) + ") td:nth-child(" + (col+1) + ")";
    let cell = document.querySelector(cellSelector);
    cell.innerHTML = "Q";
    board[row][col] = "Q";
}

function remove(row,col){
    let cellSelector = "#chessboard tr:nth-child(" +  (row + 1) + ") td:nth-child(" + (col+1) + ")";
    let cell = document.querySelector(cellSelector);
    cell.innerHTML = "";
    board[row][col] = "";
}


function fillChessBoard(arr){
    let rows = arr;
    
    let tableRows = document.querySelectorAll("#chessboard tr");
    for(let row=0; row<rows.length; row++){
        let cols = rows[row];
        for(let col=0; col< cols.length; col++){
            if(arr[row][col] == "1"){
                let cellSelector = "#chessboard tr:nth-child(" +  (row + 1) + ") td:nth-child(" + (col+1) + ")";
                let cell = document.querySelector(cellSelector);
                cell.innerHTML = "Q";
            }
        }
    }
}
```
```css
#chessboard {
            margin: 0 auto;
            border-collapse: collapse;
            background: black;
            border: 1px solid black;
        }

        #chessboard td {
            width: 40px;
            height: 40px;
            color: red;
            text-align: center;
            font-size: 25px;
        }

```

<table id="chessboard">
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
    </table>
