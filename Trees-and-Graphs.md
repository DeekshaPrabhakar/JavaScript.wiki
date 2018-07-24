```javascript
function Node(val) {
    this.val = val;
    this.visited = false;
    this.marked = false;
    this.adjacent = [];
}

function TreeNode(val) {
    this.val = val;
    this.left = null;
    this.right = null;
}

function visit(node) {
    console.log(node.val);
}

function RunCCITreesNGraphs() {
    let node0 = new Node(0);
    let node1 = new Node(1);
    let node2 = new Node(2);
    let node3 = new Node(3);
    let node4 = new Node(4);
    let node5 = new Node(5);

    node0.adjacent.push(node1);
    node0.adjacent.push(node4);
    node0.adjacent.push(node5);

    node1.adjacent.push(node3);
    node1.adjacent.push(node4);

    node2.adjacent.push(node1);

    node3.adjacent.push(node2);
    node3.adjacent.push(node4);

    // searchBFS(node0);       

    // console.log(routeBetween(node0, node4));
    // console.log(routeBetween(node4, node5));
}
```

# DFS
```javascript
function searchDFS(root) {
    if (root == null) {
        return;
    }

    visit(root);
    root.visited = true;

    for (let node of root.adjacent) {
        if (node.visited == false) {
            searchDFS(node);
        }
    }

}
```

# BFS
```javascript

function searchBFS(root) {
    let queue = new Queue();
    root.marked = true;

    queue.add(root); //add to the end of the queue

    while (!queue.isEmpty()) {
        let r = queue.remove()
        visit(r);
        for (let n of r.adjacent) {
            if (n.marked == false) {
                n.marked = true;
                queue.add(n);
            }
        }
    }
}
```

# Route between 2 nodes

```javascript
function routeBetween(start, end) {
    if (start == end) {
        return true;
    }
    let queue = new Queue();
    start.marked = true;
    queue.add(start);

    while (!queue.isEmpty()) {
        let r = queue.remove()

        for (let n of r.adjacent) {
            if (n.marked == false) {
                if (n == end) {
                    return true;
                }
                else {
                    n.marked = true;
                    queue.add(n);
                }
            }
        }
    }
    return false;

}
```


# Minimal BST from sorted array
```javascript
function createMinimalBST(arr){
    return createMinimalBSTHelper(arr, 0, arr.length -1);
}


function createMinimalBSTHelper(arr, start, end){

    if(end < start){
        return null;
    }

    let mid = (start + end) /2;
    let node = new TreeNode(arr[mid]);

    node.left = createMinimalBSTHelper(arr, start , mid - 1);
    node.right = createMinimalBSTHelper(arr, mid+1, end);
    return node;
}

```

```javascript

```