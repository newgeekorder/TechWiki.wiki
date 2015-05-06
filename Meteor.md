Back [[Home]]


## Server Methods 
A Meteor Method is a server-side function that is called client-side. Inside the server block:

```
if (Meteor.isServer) {
    Meteor.startup(function () {
        // code to run on server at startup
    });

    Meteor.methods({
       getQueue: function () {
       }
    });
}
```

