## views

## Urls
Use urls.py to expose views set in views.py.

Import view by using `from . import views`

## Templates
Django has a concept of templated html files. A template is created called base.html, all other pages will extend this template by using `{% extends 'base.html' %}`
