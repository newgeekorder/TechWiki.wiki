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
CREATE DATABASE testdata;
```
(!) Note: it seems only lowercase database names are supported

Connect to the created database
```
\connect testdata
```

to quit the terminal enter 
```
\q
```

## Creating a Table 

```
CREATE TABLE films (
    code        char(5) CONSTRAINT firstkey PRIMARY KEY,
    title       varchar(40) NOT NULL,
    did         integer NOT NULL,
    date_prod   date,
    kind        varchar(10),
    len         interval hour to minute
);
```

## Links and References 
* Official [Plsql Commands](http://www.postgresql.org/docs/current/static/sql-commands.html)
* Official  [Postgresql wiki](https://wiki.postgresql.org/wiki/Main_Page)
