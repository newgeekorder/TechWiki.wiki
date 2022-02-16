
## Query 

Query, written in Java Persistence Query Language (JPQL) syntax.

```java 
@Query("SELECT u FROM User u WHERE u.status = 1")
Collection<User> findAllActiveUsers();
```
## Native Queries 

Writing queries in native sql 

```java
@Query(
  value = "SELECT * FROM USERS u WHERE u.status = 1", 
  nativeQuery = true)
Collection<User> findAllActiveUsersNative();
```

