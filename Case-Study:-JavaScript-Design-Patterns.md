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

Here the instructor pointed out about the bug that we can come across with respect to closures.