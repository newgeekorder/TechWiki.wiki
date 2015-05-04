Back [[Home]]

## Application Monitoring
To ensure the node server keeps running one options is to use _Monit_ to restart it if it goes down. 

```
sudo apt-get install monit
``` 
Monit takes an 'rc' file in /etc/monit/monitrc a sample file is below:

```
#!monit
set logfile /var/log/monit.log
 
check process nodejs with pidfile "/var/www/NODEAPP/YOUR_APP.pid"
    start program = "/etc/init.d/node_app start"
    stop program  = "/etc/init.d/node_app stop"
    if failed port 8080 protocol HTTP
        request /
        with timeout 10 seconds
        then restart
```
To get monit started, you'll also need to change /etc/default/monit so that it contains the line 'startup=1'.