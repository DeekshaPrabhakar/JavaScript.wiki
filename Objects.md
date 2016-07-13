##Creating objects
"Literal" method
```javascript
var iPhone = {
    version: "5",
    color: "black"
}
```
"Constructor" method
```javascript
var iPhone = function(){
    this.version = "5";
    this.color = "black";
};
```
Trying to access an object's attribute that does not exist returns undefined.