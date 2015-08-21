
## Management Console 
enable management 
```
rabbitmq-plugins enable rabbitmq_management
```
stop the server
```
sudo rabbitmqctl  stop
```
and restart the server
```
sudo /etc/init.d/rabbitmq-server start
```

Open the browser at http://localhost:15672/
on a fresh installation the user "guest" is created with password "guest"