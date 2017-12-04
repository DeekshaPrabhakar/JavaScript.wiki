let and const are block ({ }) scoped.

During creation phase variable is still created in memory and set to undefined. However you are not allowed to use it until the line of code in run where variable is declared.

```javascript
console.log(name);// will give error. If it was var it would give undefined
if(true) {
   console.log(name);//error since its not run, its in memory but engine will not allow it
   let name = "Deeksha";
}
```