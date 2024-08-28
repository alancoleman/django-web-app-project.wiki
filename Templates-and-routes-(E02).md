## views

## Urls
Use urls.py to expose views set in views.py.

Import view by using `from . import views`

## Templates
Django has a concept of templated html files. A template is created called base.html, all other pages will extend this template by using `{% extends 'base.html' %}`

## Settings
Update the path to the templates folder by building a path using `PROJECT_DIR = os.path.join(BASE_DIR, "hackershack_websit` and adding to the template settings `'DIRS': [os.path.join(PROJECT_DIR, "templates")],`