## Creating objects
"Literal" method
```javascript
var iPhone = {
    version: "5",
    color: "black",//property
    ring: function(){//method
        alert("Tring Tring, Tring Tring");
    }
}
```
"Constructor" method
```javascript
var iPhone = function(){
    this.version = "5";
    this.color = "black";
    this.siri = function(){
        alert("Hello, how can I help you");
    };
};
```
Trying to access an object's attribute that does not exist returns undefined.