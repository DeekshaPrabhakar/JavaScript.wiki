```css
* {
   margin:0;
   padding:0;
   box-sizing:border-box;
}

header{
   height:95vh;
   background-size:cover;
}
```
box-sizing: padding, border not added to width or height
95vh: 95% of viewport height


## transitionend Event
Occurs when a CSS transition has completed.

```javascript
document.getElementById("divID").addEventListener("transitionend", myFunction);
```

## Transitions
change property values smoothly (from one value to another) over a given duration.

The transition effect starts when the specified property changes
```css
div {
    width: 100px;
    height: 100px;
    background: red;
    transition: width 2s;
}

div:hover {
    width: 300px;
}
```

You can add transition effect to more than one 

```css
div {
    transition: width 2s, height 4s;
}
```

The transitions can be specified one by one or using a short-hand syntax

```css
div {
    transition-property: width;
    transition-duration: 2s;
    transition-timing-function: linear;
    transition-delay: 1s;
}
/*same as*/
div {
    transition: width 2s linear 1s;
}
```

Transition + Transformation
```css
div {
    transition: width 2s, height 2s, transform 2s;
}
```

## Transforms
