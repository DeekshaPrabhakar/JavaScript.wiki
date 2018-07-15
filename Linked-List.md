
```javascript
//CLass
function LinkedListNode(value){
    this.value = value;
    this.next = null;
}

function printLinkedList(node){
    let curr = node;
    let arr = [];
    while(curr != null){
        arr.push(curr.value);
        curr = curr.next;
    }
    console.log(arr.join('->'));
}

function RunCCILinkedList() {
    let node = new LinkedListNode(1);
    node.next = new LinkedListNode(2);
    node.next.next = new LinkedListNode(4);
    node.next.next.next = new LinkedListNode(7);
    node.next.next.next.next = new LinkedListNode(3);

    printLinkedList(node);
    // deleteDupsHash(node);
    // deleteDupsNoBuffer(node);
    //printLinkedList(node);
    // console.log(printKthToLast(node, 2));
    // console.log(kthToLastNode(node, 2));
    console.log(kthToLastNodeIterative(node, 2));
}
```

# Duplicate

```javascript
function deleteDupsHash(node) {
    let set = new Set();
    let prev = null;
    while (node != null) {
        if (set.has(node.value)) {
            prev.next = node.next;
        }
        else {
            set.add(node.value);
            prev = node;
        }
        node = node.next;
    }
}
```


```javascript
function deleteDupsNoBuffer(node) {
    let curr = node;

    while (curr != null) {

        let runner = curr;
        while (runner.next != null) {
            if (runner.next.value == curr.value) {
                runner.next = runner.next.next;
            }
            else {
                runner = runner.next;
            }
        }
        curr = curr.next;
    }
}
```

# Kth to last


```javascript
function printKthToLast(head, k) {
    if (head == null) {
        return 0;
    }

    let index = printKthToLast(head.next, k) + 1;

    if (index == k) {
        console.log(k + "th to last node is " + head.value);
    }
    return index;
}
```


```javascript
function kthToLastNode(head, k) {
    let counter = { i: 0 };
    return kthToLastNodeRec(head, k, counter);
}

function kthToLastNodeRec(head, k, counter) {
    if (head == null) {
        return null;
    }

    let node = kthToLastNodeRec(head.next, k, counter);
    counter.i += 1;
    if (counter.i == k) {
        return head;
    }
    return node;
}
```


```javascript
function kthToLastNodeIterative(head, k) {
    let p1 = head;
    let p2 = head;

    for (let i = 0; i < k; i++) {
        p1 = p1.next;
    }

    while (p1 != null) {
        p1 = p1.next;
        p2 = p2.next;
    }
    return p2;
}
```