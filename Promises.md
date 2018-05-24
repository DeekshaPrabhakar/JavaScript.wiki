Many methods to handle asynchronous work but promises are the recommended option coz of flexibility, intuitive syntax and easy error handling

Promise object is used for deferred and asynchronous computations.

4 states

-Fulfilled/resolved
-Rejected - failed
- Pending
- Settled - either fulfilled or rejected

Can settle once. promises run on  main thread so its still blocking.

Promise is a constructor and can be stored in a variable

resolve leads to then
reject leads to catch

document.readystate 3 states
- loading
- interactice
- complete