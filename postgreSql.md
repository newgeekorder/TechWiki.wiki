## Installation 
```
sudo ./postgresql-9.4.1-3-linux-x64.bin
```
add to $Path
```
/opt/PostgreSQL/9.4/bin
```
Postgresql commands typically need to run as postgress 
```
sudo su postgres
```

## Postgresql Commands 

* pg_ctl - postgresql control 


Starting/Stopping the Server. To stop the server, use:
```
$ pg_ctl stop
```
where $PGDATA is expected to be the location of the data folder 
or 

## Creating a Database 
Again as postgres user 
```
$ plsql 
```
will take you to the shell and 

```
CREATE DATABASE lusiadas;
```
or a more elaborate example:
```
CREATE DATABASE IF NOT EXISTS testDb
    WITH OWNER = postgres
    ENCODING = 'UTF8'
    CONNECTION LIMIT = -1;
```
to quit the terminal enter 
```
\q
```

## Links and References 
* Official [Plsql Commands](http://www.postgresql.org/docs/current/static/sql-commands.html)
* Official  [Postgresql wiki](https://wiki.postgresql.org/wiki/Main_Page)
