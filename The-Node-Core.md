# Servers and Clients

Server is just a computer performing services and Client is a computer that asks for services.
   
                    Request
                  ---------->    
        Client                  Server
                  <----------
                   Response

# What does JavaScript need to manage a server?

- ways to deal with files
- ways to deal with database
- ability to communicate over the internet
- ability to accept requests and send responses (in the standard format)
- way to deal with work that takes a long time

These are the things that JavaScript does not have which NodeJS provides.

There are 2 sides of NodeJS: the C++ core and the JavaScript core

# The C++ Core

NodeJS is written in C++ that's embedding V8. NodeJS is using V8 engine throughoutyt to process and execute JavaScript code. So C++ core is a core of features built in C++ and made available to JavaScript via the hooks in the V8 engine.

# The JavaScript Core

There is plenty of C++ utilities within NodeJS however there is actually pure JavaScript code too that helps us to use those C++ features and most of these JavaScript are wrappers for C++ features.

Node is a framework and also a library of code and we have a baseline to help us make it easier to write our own JavaScript.

# Run JavaScript in Node

Install node and then create a js file app.js and add some code

```javascript
var a = 1;
var b = 2;
var c = a +b;
console.log(c);
```

CD to the directory which has the app.js file and you can execute it by using the command node

```cmd
node app.js
```

You always give Node an entry point, a single JavaScript file to run that it will execute.


