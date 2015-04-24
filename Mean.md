```
$ npm install -g mean-cli
$ mean init <myApp>
$ cd <myApp> && npm install
```

Starting a mean app 

```
grunt
```

not surprisingly the application expects mongo to be present, for development purposes one may want to configure a local data path as well as use small file size option 

```
mongod --datapath \home\richard\data --smallfiles 
```
