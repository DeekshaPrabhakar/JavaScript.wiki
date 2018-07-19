# Stack

```javascript
function Stack() {
    this.top = null;
}

function StackNode(data){
    this.data = data;
    this.next = null;
}

Stack.prototype.push = function (item) {
    let t = new StackNode(item);
    t.next = top;
    top = t;
}

Stack.prototype.pop = function () {
    if (this.top == null) {
        throw Error("Pop Failed. Stack is empty");
    }
    
    let item = this.top.data;
    top = top.next;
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
```

# Queue

```javascript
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
        last.next = t;
    }
    last = t;

    if(first == null){
        first = last;
    }
}

Queue.prototype.remove = function () {
    if (this.first == null) {
        throw Error("Remove Failed. Queue is empty");
    }
    
    let data = this.first.data;
    first = first.next;
    if(first == null){
        last = null;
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
