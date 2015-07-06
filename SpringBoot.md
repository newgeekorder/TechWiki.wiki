
## Static Content 
By default Spring Boot will serve static content from a directory called /static (or /public or /resources or /META-INF/resources) 

### Templates 

Spring Boot includes auto-configuration support for the following templating engines:

* FreeMarker, Groovy, Thymeleaf, Velocity, Mustache
* **Note** JSPs should be avoided as there are issues for using them with embedded servlets 
*  Templates will be picked up automatically from ```src/main/resources/templates```.


## Links and Reference 
* [Spring Boot Docs](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/index.html)
* [Spring Boot Samples](https://github.com/spring-projects/spring-boot/tree/master/spring-boot-samples)