# Single Threaded:
One command is being executed at a time.

# Synchronous Execution:
One at a time and in order that it appears.

JavaScript is single threaded, synchronous execution in its behavior.

# Execution Stack
Every time a function is called a new execution context is created for that function. The this variable is created for that function. The variables and functions are created in the creation phase within that execution context. And then the code is executed line by line.

Every time a function is invoked, even if it's calling itself, a new execution context is created and put on top of the execution stack, and once it finishes running is popped off the stack. And what is on top of the execution stack is what is currently running, line by line, synchronously.