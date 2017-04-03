My current understanding of async and Meteor (I will put something like this in the wiki, just getting my thoughts down):

## Async is treated differently on server and client side

### Server side:

Recall that our server side is effectively just Node.js
Node.js has messy callbacks that are subjectively kinda bad
Meteor resolves this by wrapping async functions such that they work as if they’re synchronous via FIBERS
If you’re using a Node Package, it will have callbacks, but we’re using meteor and therefore DO NOT WANT CALLBACKS
Meteor has a built in thing to handle this `Meteor.wrapAsync()` that ‘fiber-ifies’ a function that takes a callback as its last function
You can then just treat the newly wrapped function as if it returns its response!

So, if you’re defining a server side `Meteor.methods()` *it should not have any callbacks*, it should *return a value*

https://docs.meteor.com/api/core.html#Meteor-wrapAsync


### Client Side:

Okay so now my Meteor.method is returning values, but it doesn’t seem to on the client side!??!
That’s because client side meteor still uses callbacks. You need to pass a `function(error, result)` as the last parameter to a `Meteor.call()`and whatever that call “returns” will come through via `result`. This is necessary because the server calls are inherently asynchronous