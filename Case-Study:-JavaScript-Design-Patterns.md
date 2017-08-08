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

Next step the requirements changed again, this time to have a list of cats and clicking on any to update the display area with the selected cat. At this point my code was working but not scalable/readable and involved inline event listeners.

I needed to learn better organizational techniques so my applications are stable and bug-free, cleanly written and they scale well and are extensible.

Spaghetti code is easily avoidable once we know how to avoid it. The problem is things get really messy when you connect things together. And an application is ultimately all about connecting pieces of code to each other. But if we connect all the pieces to all the other pieces, suddenly you can't move anything around anymore. 

## Separation of Concerns:
We can separate our code into fundamentally different pieces. No matter how the size of the application, programmers like to organize everything into buckets: Model, View and Controller

**Model**: 
All the data is stored here which includes data from the server and from the user.

**View**: 
This is all the stuff user see and interacts with includes DOM elements, input elements, buttons and images. This is user's interface to the application both for giving and ready data. 

**Controller**:
Connects Model and View. Controller provides the separation of concerns that is needed when we're building applications. This holds things together but also keeps them separate enough to allow changes in individual pieces without disturbing the rest i.e., view can be changed without disturbing the model or we can change the way we store data in the model without disturbing the view.



