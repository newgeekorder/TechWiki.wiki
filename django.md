Back to [[Home]] or [[Python]]

creating a site 
```python
django-admin startproject mysite
```
and the default project can be started with 

```console
python manage.py runserver
or 
python manage.py runserver 0.0.0.0:8000
```

### Django Structure 
```
mysite/
    manage.py
    mysite/
        __init__.py
        settings.py
        urls.py
        wsgi.py
```
These files are:


* **manage.py**: A command-line utility that lets you interact with this Django 
* **mysite/__init__.py:** An empty file that tells Python that this directory should be considered a Python package. 
* **mysite/settings.py:** Settings/configuration for this Django project.
* **mysite/urls.py:** The URL declarations for this Django project; a “table of contents” of your Django-powered site. 
* **mysite/wsgi.py:** An entry-point for WSGI-compatible web servers to serve your project. 