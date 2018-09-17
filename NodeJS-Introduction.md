# Processors, Machine code and C++

**Microprocessor** is a small machine with very small parts that works with electrical inputs and does a job. Each microprocessor has a different language/instructions set that they understand. This set of instructions is called machine code.

Machine code
programming language spoke by computer processors. Every program we run on our machine has been converted(compiled) into machine code. All code eventually becomes machine code.

Machine code is not easy to understand hence there are abstractions added and we write in high-level languages

              JavaScript
                   |
                 C/C++
                   |
           Assembly Language
                   |
            Machine Language
                   |
             Microprocessors


When we write programs using NodeJS we write in JavaScript but Node itself is written in C++. And V8 the javascript engine is also written in C++.

ECMAScript is a standard JavaScript is based on. 

# V8: The JavaScript Engine 
is a JavaScript engine that converts JavaScript to machine code and is written in C++. JavaScript engine follows the ECMAScript standard on how the language works and what features it should have. V8 sits at the core of NodeJS.

V8 is Google's [open source JavaScript engine](https://github.com/v8/v8/wiki)

V8 can run standalone or embedded in any C++ program. This is how Node has embedded V8. Since Node is another C++ program embedding V8, along with V8 features, I can add my own features too.

**Modules** is a reusable block of code, whose existence doesn't affect other code.

**CommonJS Modules** is an agreed upon standard for how code modules should be structured.

**Object literal** is a sequence of name value pairs separated by commas surrounded by curly braces.