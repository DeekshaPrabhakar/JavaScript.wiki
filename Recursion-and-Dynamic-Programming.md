# Staircase

```javascript
//how many in the first jump
function tripleStepRecursive(n) {
    //base case
    if (n <= 0) {
        return 0;
    }
    else if (n == 1) {
        return 1;
    }
    else {
        return tripleStepRecursive(n - 1) + tripleStepRecursive(n - 2) + tripleStepRecursive(n - 3);
    }
}

function tripleStepMemo(n, memo) {
    //base case
    if (n <= 0) {
        return 0;
    }
    else if (n == 1) {
        return 1;
    }
    else if (memo[n] == 0) {
        memo[n] = tripleStepRecursive(n - 1) + tripleStepRecursive(n - 2) + tripleStepRecursive(n - 3);
    }
    return memo[n];
}

```

# Robot
```javascript

function initGrid(n) {
    let grid = new Array();
    for (let i = 0; i < n; i++) {
        grid.push(new Array(n).fill(""));
    }
    return grid;
}

function drawGrid(id, grid, arr) {

    let row = [];
    let col = [];
    let table = [];
    table.push("<table id=" + id + ">");
    let rows = numRowsGrid(grid);
    let cols = numOfColsGrid(grid);

    for (let i = 0; i < rows; i++) {
        row = [];
        col = [];
        row.push("<tr>");

        for (let j = 0; j < cols; j++) {
            col.push("<td>" + arr[i][j] + "</td>");
            grid[i][j] = arr[i][j];
        }
        row.push(col.join(''));
        row.push("</tr>");
        table.push(row.join(''));
    }
    table.push("</table>");
    document.getElementById("mazeDiv").innerHTML = table.join('');
}


function escapeGrid(grid, row, col) {
    console.log(row + "," + col);
    //base case - is escaped
    if (reachedDestination(row, col, grid)) {
        markGrid(row, col, grid);
        return true;
    }
    else if (isWall(row, col, grid) || isTainted(row,col, grid)) {
        return false;
    }
    else if (isOpen(row, col, grid) && !isTainted(row,col, grid)) {
        //move one step in one direction // markGrid where I'm standing
        markGrid(row, col, grid);

        //go right
        let result = escapeGrid(grid, row, col + 1) || escapeGrid(grid, row + 1, col);

        //unchoose
        if (!result) {
            taintGrid(row, col, grid);
        }
          
        return result;
    }
    else {
        return false;
    }
}


function inBoundsGrid(row, col, grid) {
    let rows = numRowsGrid(grid);
    let cols = numOfColsGrid(grid);

    return row >= 0 && row < rows && col >= 0 && col < cols;
}

function reachedDestination(row, col, grid) {
    let rows = numRowsGrid(grid) - 1;
    let cols = numOfColsGrid(grid) - 1;

    return row == rows && col == cols;
}

function isWall(row, col, grid) {
    return grid[row][col] == "W";
}

function isOpen(row, col, grid) {
    return grid[row][col] == "";
}

function numRowsGrid(grid) {
    return grid.length;
}

function numOfColsGrid(grid) {
    return grid[0].length;
}

function taintGrid(row, col, grid) {
    let cellSelector = "#grid tr:nth-child(" + (row + 1) + ") td:nth-child(" + (col + 1) + ")";
    let cell = document.querySelector(cellSelector);
    cell.innerHTML = "T";
    grid[row][col] = "T";
}

function untaintGrid(row, col, grid) {
    let cellSelector = "#grid tr:nth-child(" + (row + 1) + ") td:nth-child(" + (col + 1) + ")";
    let cell = document.querySelector(cellSelector);
    cell.innerHTML = "";
    grid[row][col] = "";
    grid[row][col] = "";
}

function markGrid(row, col, grid) {
    let cellSelector = "#grid tr:nth-child(" + (row + 1) + ") td:nth-child(" + (col + 1) + ")";
    let cell = document.querySelector(cellSelector);
    cell.innerHTML = "X";
    grid[row][col] = "X";
}

function unmarkGrid(row, col, grid) {
    let cellSelector = "#grid tr:nth-child(" + (row + 1) + ") td:nth-child(" + (col + 1) + ")";
    let cell = document.querySelector(cellSelector);
    cell.innerHTML = "";
    grid[row][col] = "";
    grid[row][col] = "";
}

function isMarkedGrid(row, col, grid) {
    return grid[row][col] == "Y";
}

function isTaintedGrid(row, col, grid) {
    return grid[row][col] == "X";
}
```