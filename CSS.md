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
A transformation is an effect that lets an element change shape, size and position. CSS supports 2D and 3D transformations.

CSS transforms allows to 
- translate(move according to (x,y) params, 
- rotate, 
- scale and 
- skew (an oblique angle) elements

## transform Property
applies a 2D or 3D transformation to an element. This property allows you to rotate, scale, move, skew, etc., elements.

### translate
moves an element from its current position (according to the parameters given for the X-axis and the Y-axis).
```css
div {
    transform: translate(50px, 100px);
}
```
moves the element 50 pixels to the right, and 100 pixels down from its current position

### rotate
rotates an element clockwise or counter-clockwise according to a given degree.
```css
div {
    transform: rotate(20deg);
}
```
rotates the element counter-clockwise with 20 degrees

### scale
increases or decreases the size of an element (according to the parameters given for the width and height)
```css
div {
    transform: scale(2, 3);
}
```
increases the element to be two times of its original width, and three times of its original height.

### skewX
skews an element along the X-axis by the given angle
```css
div {
    transform: skewX(20deg);
}
```
skews the element 20 degrees along the X-axis.


### skewY
skews an element along the Y-axis by the given angle
```css
div {
    transform: skewY(20deg);
}
```
skews the element 20 degrees along the Y-axis.

### skew
skews an element along the X and Y-axis by the given angles.
```css
div {
    transform: skew(20deg, 10deg);
}
```
skews the element 20 degrees along the X-axis, and 10 degrees along the Y-axis.

### matrix
method combines all the 2D transform methods into one. The take six parameters, containing mathematical functions, which allows you to rotate, scale, move (translate), and skew elements. The parameters are: matrix(scaleX(),skewY(),skewX(),scaleY(),translateX(),translateY())
```css
div {
    transform: matrix(1, -0.3, 0, 1, 0, 0);
}
```

## transform-origin Property
allows you to change the position of transformed elements. 2D transformations can change the x- and y-axis of an element. 3D transformations can also change the z-axis of an element.This property must be used together with the transform property. Default value is 50% 50% 0.


## CSS variables & update using JS

### The var() Function
Variables in CSS should be declared within a CSS selector that defines its scope. For a global scope you can use either the :root or the body selector.

The variable name must begin with two dashes (--) and is case sensitive!

The syntax of the var() function is as follows:

var(custom-name, value)

```css
:root {
    --main-bg-color: coral; 
}

#div1 {
    background-color: var(--main-bg-color); 
}

#div2 {
    background-color: var(--main-bg-color);
}
```

#### update using JS

```javascript

```