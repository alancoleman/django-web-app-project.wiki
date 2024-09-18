## Hackershack
* How to make a website with Python and Django - TEMPLATES AND ROUTES (E02)
* https://www.youtube.com/watch?v=MbpROY52R7w

## views

## Urls
Use urls.py to expose views set in views.py.

1. Import view by using `from . import views`
2. Import Django path and include modules from `django.urls import path, include`

## Templates
Django has a concept of templated html files. A template is created called base.html, all other pages will extend this template by using `{% extends 'base.html' %}`

## Settings
Update the path to the templates folder by building a path using `PROJECT_DIR = os.path.join(BASE_DIR, "hackershack_websit` and adding to the template settings `'DIRS': [os.path.join(PROJECT_DIR, "templates")],`

## view the boilerplate site locally
http://localhost:8000/about

## Commit the project to Git
At this stage the project should look somthing like this:
https://github.com/alancoleman/django-web-app-project/commit/15561cc41fea872aeacdf5d71e21070855e22dfd