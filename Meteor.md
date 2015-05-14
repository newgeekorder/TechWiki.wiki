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

## Meteor Presentations

<center>
<iframe src="https://docs.google.com/presentation/d/1m0k2XTypEvzbvEOH6NK63XboHwry7r6EyRfElbnNhy8/embed?start=false&loop=false&delayms=3000" frameborder="0" width="580" height="399" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>
</center>
