Previously strings were concatenated together using the string concatenation operator (+)

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let name = firstName + " " + lastName;
```

This works but get complicated for multi-line strings.

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let favQuote = "You can't connect the dots looking forward; you can only connect them looking backwards." + "\n" +
"So you have to trust that the dots will somehow connect in your future." + "\n" +
"You have to trust in something - your gut, destiny, life, karma, whatever." + "\n" +
"This approach has never let me down, and it has made all the difference in my life." + "\n" + 
"- " + firstName + " " + lastName;
```

# Template Literals
Are string literals which include embedded expressions.

Denoted with backticks(``) instead of single or double quotes, template literals can hold placeholders represented like ${expression}.

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let msg = `${firstName} ${lastName} was awesome!`;
```

For multi line quotes:

```javascript
const firstName = "Steve";
const lastName = "Jobs";
let favQuote = `You can't connect the dots looking forward; you can only connect them looking backwards.
So you have to trust that the dots will somehow connect in your future.
You have to trust in something - your gut, destiny, life, karma, whatever.
This approach has never let me down, and it has made all the difference in my life.
- ${firstName} ${lastName}`;
```