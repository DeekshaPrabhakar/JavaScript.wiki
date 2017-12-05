**JSON** is just a way of grouping/representing data so that it can be retrieved easily.

Previously data was being sent using many formats, most common being xml. So to send a person object it would be something like this:
```xml
<person>
   <firstname>Deeksha</firstname>
   <lastname>Prabhakar</lastname>
</person>
```
If you had to send 10 person objects, it would be a waste of bandwidth with characters for the opening and closing tags. 
Hence came JSON.

**JSON is inspired from the JavaScript's object literal notation**. It's just a string of data and looks like object literal syntax except for some differences:
- JSON property names should be strings
- JSON doesn't let you put functions as values

Since its so similar to JavaScript and it can understand it so easily, it comes with built-in methods to convert between the two.
- **JSON.stringify**(object): converts the object to a JSON string.
- **JSON.parse**(string): converts the string to a JavaScript object.

```javascript
var person = {
   firstName: "Deeksha",
   lastName: "Prabhakar"
};
console.log(JSON.stringify(person));//{"firstName":"Deeksha","lastName":"Prabhakar"}

var personJSON = '{"firstName":"Deeksha","lastName":"Prabhakar"}';
console.log(JSON.parse(personJSON));//javascript object {firstName: "Deeksha", lastName: "Prabhakar"}

```

Most of the time JSON is built on the server side and the data represented in a JSON format is returned in your AJAX request which is then parsed and displayed accordingly on the browser (client-side).

Now lets dive in and learn more.

Take a scenario where you need to list a person's first name, last name and age. Below is a sample data.

    1) Jake Gordon, 29
    2) Jimmy Blake, 39
    3) Brad Smith, 49

So, if this data is returned from the database as JSON,  it would look something like this:
```json
[
    {
        "FirstName": "Jake ","LastName": "Gordon","Age": "29"
    },
    {
        "FirstName": "Jimmy","LastName": "Blake","Age": "39"
    },
    {
        "FirstName": "Brad","LastName": "Smith","Age": "49"
    }
]
```
So the format is: [{ "Identifier1": "Value1", "Identifier2": "Value2", "Identifier3" : "Value3"}. The values can be retrieved using identifiers.

You can cut and paste this in any JSON Viewer online and take a look at the objects formed.

Now since we don't want to do all the server side stuff now, lets copy and paste the above JSON inside a div tag and then take that and parse it and list it in a table.
```html
<html>
<head>
    <title>JSON Test page</title>
</head>
<body>
    <h1>People List</h1>
    <table id="peopleTbl"></table>
    <div id="jsonData" style="display:none">
        [{"FirstName":"Jake","LastName":"Gordon","Age":"29"},
        {"FirstName":"Jimmy","LastName":"Blake","Age":"39"},
        {"FirstName":"Brad","LastName":"Smith","Age":"49"}]
    </div>
</body>
</html>
```
Now the next step is to read the data in your JavaScript from the "jsonData" div and parse it and create table rows and cells on the fly. So when your html test page loads you should see the below table.

Name
Age
Jake Gordon
29
Jimmy Blake
39
Brad Smith
49

You can see the Java Script code below.
```html
<html>
<head>
  <title>JSON Test page</title>
  <script src="//ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js">
  </script>
  <script type="text/javascript">
     function createRow(cell1Data, cell2Data){
       return "<tr><td>" + cell1Data + "</td><td>" + cell2Data + "</td></tr>";
     }
 
    $(document).ready(function () {
      var jsonObj = eval($("#jsonData").html().trim()); 
      var cells = "<tr><th>Name</th><th>Age</th></tr>";
      for (var i = 0; i < jsonObj.length; i++) {
        cells += createRow(jsonObj[i].FirstName + " " + jsonObj[i].LastName, 
                 jsonObj[i].Age);
      };
      $("#peopleTbl").html(cells);
   });
  </script>
</head>
<body>
    <h1>People List</h1>
    <table id="peopleTbl" border="1"></table>
    <div id="jsonData" style="display:none">
        [{"FirstName": "Jake","LastName": "Gordon","Age": "29"},
         {"FirstName": "Jimmy","LastName": "Blake","Age": "39"},
         {"FirstName": "Brad","LastName": "Smith","Age": "49"}]
    </div>
</body>
</html>
```
Identifiers can have an object as its value. For the above example, lets say we want to list the address, then the JSON would look like:
```json
[
    {
        "FirstName": "Jake ","LastName": "Gordon","Age": "29",
        "Address":{
           "Street":"abcd street",
           "City":"Alameda",
           "State":"California",
           "Zipcode":"94501"
         }
    },
    {
        "FirstName": "Jimmy","LastName": "Blake","Age": "39",
        "Address":{
           "Street":"def street",
           "City":"Berkley",
           "State":"California",
           "Zipcode":"94608"
         }
    },
    {
        "FirstName": "Brad","LastName": "Smith","Age": "49",
        "Address":{
           "Street":"xyz street",
           "City":"Los Altos",
           "State":"California",
           "Zipcode":"94022"
         }
    }
]
```
The identifiers can have an array of objects as its value too. If the phone numbers are listed, it would look like:
```json
[
    {
        "FirstName": "Jake ","LastName": "Gordon","Age": "29",
        "Address":{
           "Street":"abcd street",
           "City":"Alameda",
           "State":"California",
           "Zipcode":"94501"
         },
         "Phone":[
           {"Number":"(123)456-7891", "Type":"Android"},
           {"Number":"(123)121-3141", "Type":"iPhone"}
         ]
    },
    {
        "FirstName": "Jimmy","LastName": "Blake","Age": "39",
        "Address":{
           "Street":"def street",
           "City":"Berkley",
           "State":"California",
           "Zipcode":"94608"
         },
        "Phone":[
           {"Number":"(516)171-8192", "Type":"Android"},
           {"Number":"(212)223-2425", "Type":"iPhone"}
        ]
    },
    {
        "FirstName": "Brad","LastName": "Smith","Age": "49",
        "Address":{
           "Street":"xyz street",
           "City":"Los Altos",
           "State":"California",
           "Zipcode":"94022"
         },
         "Phone":[
           {"Number":"(262)728-2930", "Type":"Android"},
           {"Number":"(313)233-3435", "Type":"iPhone"}
         ]
    }
]
```
While parsing you will access the address like 
     jsonObj[i].Address.Street, jsonObj[i].Address.City, 
  jsonObj[i].Address.State & jsonObj[i].Address.Zipcode

For phone numbers, you would need to consider it as another json object:
```javascript
    var phoneObj = jsonObj[i].Phone;
    for (var i = 0; i < jsonObj.length; i++) {
        cells += createRow(phoneObj[i].Type, phoneObj[i].Number);
    }; 
```
