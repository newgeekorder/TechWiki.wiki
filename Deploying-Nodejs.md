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

## PM2

Another useful option is PM2, which is a process manager for Node.js applications. PM2 provides an easy way to manage and daemonize applications (run them as a service).
```
sudo npm install pm2 -g
```

Then to start the application in the background: 
```
pm2 start hello.js
```

## Security 

One option but probably not the  best way is to route data via the IPTable configuration 

As we don't want to run our node proxy as root, we can use an IPTables rule which will send all of the port 80 traffic over to our proxy. To do so, enter this into your terminal:
```
iptables -t nat -I PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 800
```

## Running with Apache Web Server 

.htaccess magic:
```
    # This is the .htaccess file in our document root.
    Options +FollowSymLinks -Indexes -MultiViews
    
    <IfModule mod_rewrite.c>        
        RewriteEngine on
        
        # Simple URL redirect:
        RewriteRule ^test.html$ http://arguments.callee.info:8000/test/ [P]
        
        # More complicated (the user sees only "benchmark.html" in their address bar)
        RewriteRule ^benchmark.html$ http://arguments.callee.info:8000/node?action=benchmark [P]
        
        # Redirect a whole subdirectory:
        RewriteRule ^node/(.+) http://arguments.callee.info:8000/$1 [P]       
    </IfModule>
```