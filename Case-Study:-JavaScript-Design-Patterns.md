# Background
Documenting the path, struggle and findings as I am doing Udacity's <a href="https://classroom.udacity.com/courses/ud989">JavaScript Design Patterns</a> course.

The starting project was to build a Cat clicker where every time you click on a cat, the number next to it is incremented. I hate cats, so I did Butterfly clicker (couldn't find cute elephants pics).

First it was just one cat, then requirements changed and it was 2 cats and we were asked not to hard-code data.

At this point, my code looked like this:

```html
<div id="main">
    <h1>Butterfly Clicker</h1>
    <div id="insertButterflies">
    </div>
</div>
```

```css
#main { max-width: 80%; margin: 0 auto; }
#insertButterflies label { display: block; margin: 10px 0; font-weight: bold; }
```

```javascript
$(document).ready(function () {
    buttterFlyClicker.init();    
});

var buttterFlyClicker = {
    catObjects: [{ "name": "Orange", "imageUrl": "images/Orange.jpg", "clickCount": 7 }, { "name": "Browny", "imageUrl": "images/Browny.jpg", "clickCount": 23 }],
    init: function(){
        for (var i = 0; i < buttterFlyClicker.catObjects.length; i++) {
            var butterfly = buttterFlyClicker.catObjects[i];
            $("#insertButterflies").append('<div><h2>' + butterfly.name + '</h2><img src="' + butterfly.imageUrl + '" onclick=\"buttterFlyClicker.updateCount(this);\" /><label>' + butterfly.clickCount + '</label></div>');
        }
    },
    updateCount: function (id) {
        var lbl = $(id).next();
        var num = parseInt($(lbl).html());
        num++;
        $(lbl).html(num);
    }
};
```

Here the instructor pointed out a bug that we can come across with respect to closures.

Let's say you have an array of elements and you are looping through them and want to alert the number when that number element is clicked

```javascript
var nums = [1,2,3];

for (var i = 0; i < nums.length; i++) {
    var num = nums[i];    
    var elem = document.createElement('div');
    elem.textContent = num;
   
    elem.addEventListener('click', function() {
        alert(num);
    });    
    document.body.appendChild(elem);
};
```
We might expect to see 1, 2 and 3 alerted but we get the last number 3 all the time we click.

This is because the value of **num** keeps changing in the for loop but the event handler function is executed when the element is clicked by which num would have been set to last element 3.

The fix involves use of **closures**. We can create an inner scope to hold the value of num at the exact time the event handler is added.

```javascript
elem.addEventListener('click', (function(numCopy) {
    return function() {
        alert(numCopy)
    };
})(num));
```
The outer function is immediately invoked by passing num into numCopy, so even if num changes numCopy won't be affected.

Next step the requirements changed again, this time to have a list of cats and clicking on any to update the display area with the selected cat. At this point [my code](https://github.com/DeekshaPrabhakar/JavaScript/blob/master/ButterflyClickerPremium.html) was working but not scalable/readable, involved inline event listeners and not meeting industry standards.

I needed to learn better organizational techniques so my applications are stable, bug-free, cleanly written and they scale well and are extensible.

Spaghetti code is easily avoidable once we know how to avoid it. The problem is things get really messy when you connect things together. And an application is ultimately all about connecting pieces of code to each other. But if we connect all the pieces to all the other pieces, suddenly you can't move anything around anymore. 

## Separation of Concerns:
We can separate our code into fundamentally different pieces. No matter how the size of the application, programmers like to organize everything into buckets: Model, View and Controller

**Model**: 
All the data is stored here which includes data from the server and from the user.

**View**: 
This is all the stuff user see and interacts with includes DOM elements, input elements, buttons and images. This is user's interface to the application both for giving and ready data. 

**Controller**:
Connects Model and View. Controller provides the separation of concerns that is needed when we're building applications. This holds things together but also keeps them separate enough to allow changes in individual pieces without disturbing the rest i.e., view can be changed without disturbing the model or we can change the way we store data in the model without disturbing the view.

At this point we started with this [pizza repository code](https://github.com/udacity/ud989-pizzamvo) to learn separation on concerns. 

Using this I attempted to redo my butterfly clicker code and will be noting each point.

### `<meta charset="utf-8">`
The editors generally plug this in and we kind of know what it is but can't really tell the proper definition. This meta tag specifies what character set is your website written with.

**Definition of UTF-8:**
    UTF-8 (U from Universal Character Set + Transformation Format—8-bit) is a character encoding capable of encoding all possible characters (called code points) in Unicode. The encoding is variable-length and uses 8-bit code units.

### `<meta name="viewport" content="width=device-width, initial-scale=1">`
 This is used to make your site responsive i.e., the browser will (probably) render the width of the page at the width of its own screen. So if that screen is 320px wide, the browser window will be 320px wide, rather than way zoomed out and showing 960px (or whatever that device does by default, in lieu of a responsive meta tag).

### JavaScript Templating
is useful when you have dynamic content but don't have server-side templating available.

It also arguably minimize the amount of data returned to the client (ex. data as an object or JSON instead of the entire markup) making sites faster and servers more responsive by lowering bandwidth and load.





### Acknowledgements
1. [JavaScript Design Patterns - Udacity](https://classroom.udacity.com/courses/ud989)
2. [Responsive](https://css-tricks.com/snippets/html/responsive-meta-tag/)
3. [View port](https://developer.mozilla.org/en-US/docs/Mozilla/Mobile/Viewport_meta_tag)
4. [meta tag](https://stackoverflow.com/questions/29869743/what-is-meta-charset-utf-8)
5. [JavaScript Template](https://jonsuh.com/blog/javascript-templating-without-a-library/)



