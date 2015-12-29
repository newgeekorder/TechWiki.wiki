Back to [[Home]]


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


## Links and Reference 
* [flask](http://flask.pocoo.org/)
