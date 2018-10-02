# JavaScript is synchronous

Asynchronous: More than one process is running simultaneously.
Synchronous: One process executing at a time.

NodeJS is asynchronous but V8 is not. JavaScript is synchronous running one line of code at a time, but NodeJS which has V8 embedded can do other things. While V8 is running JS converting it to machine language, executing it etc., Node can do other things. When we say asynchronous JavaScript, we are not talking about Javascript but rather whatever the JavaScript engine is sitting inside of like browser or Node.

