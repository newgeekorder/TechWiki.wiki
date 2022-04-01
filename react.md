# React and Gradle 
Using the node plugin we can execute node command to develop, test and deploy 

```java
    id "com.github.node-gradle.node" version "3.2.1"
```
so for react dev start we can 
```
task start(type: NpmTask, dependsOn: npmInstall) {
    args = ['run', 'start']
}
```
bundle for production build 
```
task bundle(type: NpmTask, dependsOn: npmInstall) {
    args = ['run', 'build']
}



# Header Elements 
* react helmet plugin

# React Sass
1)First install sass dependency using npm:

npm install sass

2)Import your sass file to your componentName.js file

import '../scss/FileName.scss';

## Static Site 
https://yasoob.me/posts/how-to-prerender-react-apps-using-prerender-io-seo/


assemble.dependsOn(bundle)
```


## Data Tables 

* https://react.rocks/tag/DataTable