Back to [[Home]]

## Api 
* http://python-eve.org/

## Dashboard 
* [pyxley](http://multithreaded.stitchfix.com/blog/2015/07/16/pyxley/)


## Flask 
Flask can start as simple script/microservice for python webapps 

```python 
from flask import Flask
from flask import render_template

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello World!"

@app.route("/test")
def test():
    return "Hello World!"

@app.route('/hello')
def index():
    user = {'name': 'Richard'}  # fake user
    return render_template('hello.html',
                           title='Home',
                           name='Richard Donovan')


if __name__ == "__main__":
    app.debug = True
    app.run()
```

This example will 
* run in dev mode auto reloading the script ```app.debug = True```
* use templates in the ```templates``` folder 


## Plugins 
* AssetPack: dynamic, object oriented, verified asset blocks for jinja templates.
* Periodic2: local, and global, tracked periodic tasks that can be run on clustered dashboard server instances.
* PluginSystem: which allows bootstrapping arbitrary git repositories into the flask application as plugins, which get their own endpoints, web socket connections, and "window" on the main interface. All web socket connects are multiplexed from the client, and between server instances, so if two plugins on the same page are using the same backend data only a single periodic task is spawned and reported to every client. Periodic tasks are only run while someone is "looking" at them via the interface.

## Flask and Javascript binding 
* http://rivetsjs.com/

## Wsgi Web Servers (for Flask etc) 
Flask can be deployed to wsgi web servers like:

* http://gunicorn.org/
* http://www.tornadoweb.org/
* https://twistedmatrix.com/trac/wiki/TwistedWeb

and can be deployed inside [[Docker]]

* [How to containerize](https://www.digitalocean.com/community/tutorials/docker-explained-how-to-containerize-python-web-applications)

## Charts 
* https://github.com/mher/chartkick.py
## Static Sites 
* [Pelican](http://blog.getpelican.com/)

## Blgging 
* [Simple](https://github.com/orf/simple) a simple blog in Flask

## Scraping 
* [Cyborg](http://tomforb.es/scraping-websites-with-cyborg)

## Links and Reference 
* [flask](http://flask.pocoo.org/)
* [flask boost](https://pypi.python.org/pypi/Flask-Boost/0.7.0) a LAMP type stack for Flask with DB and reload 
* [flask awesome](https://github.com/humiaozuzu/awesome-flask)  list 
