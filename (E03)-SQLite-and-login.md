## Hackershack
* How to make a website with Python and Django - LOGIN (E03)
* https://www.youtube.com/watch?v=Rz6racFuW_Q&t=779s

## SQLite
Later on in the process data will be stored in a PostgreSQL database. For now data will be stored locally in a SQLite database that is essentially a file in the directory. Whilst still only a file it can be edited using a GUI like DB Browser for SQLite. The SQLite database starts as empty.

## Migrations
During the server start command `python manage.py runserver` some unapplied migration errors appear that look something similar to this: `You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.`
`Run 'python manage.py migrate' to apply them.`

This is because there are no database tables available yet. To create the database tables run:

`python manage.py migrate`

The migrate command above will create everything required in terms of database tables and will return something like this:

*   Applying contenttypes.0001_initial... OK
*   Applying auth.0001_initial... OK
*   Applying admin.0001_initial... OK
*   Applying admin.0002_logentry_remove_auto_add... OK
*   Applying admin.0003_logentry_add_action_flag_choices... OK
*   Applying contenttypes.0002_remove_content_type_name... OK
*   Applying auth.0002_alter_permission_name_max_length... OK
*   Applying auth.0003_alter_user_email_max_length... OK
*   Applying auth.0004_alter_user_username_opts... OK
*   Applying auth.0005_alter_user_last_login_null... OK
*   Applying auth.0006_require_contenttypes_0002... OK
*   Applying auth.0007_alter_validators_add_error_messages... OK
*   Applying auth.0008_alter_user_username_max_length... OK
*   Applying auth.0009_alter_user_last_name_max_length... OK
*   Applying auth.0010_alter_group_name_max_length... OK
*   Applying auth.0011_update_proxy_permissions... OK
*   Applying auth.0012_alter_user_first_name_max_length... OK
*   Applying sessions.0001_initial... OK

Once this has been run, check the database and observe the tables. Also on `python manage.py runserver` the errors will no longer appear.

## Authentication middleware

Django has user authentication built in. In the settings.py file observe the following Application definition:

`'django.contrib.auth.middleware.AuthenticationMiddleware',`

This saves information in a session cookie. That information informs that app of something to look up in the database when dealing with an http request, like identity etc.

Note also the installed apps that Django comes bundled with `'django.contrib.auth'`. The Auth app is going to be used in this tutorial so ensure that it is available.

## Login pages

Add a new template folder called accounts, with 2 new pages for login and profile. These can be seen in the commit at the bottom of this page.

Update urls.py with Django Authentication module and accounts login and logout urlpatterns.

### login.html
In the form, note the `{% csrf_token %}`, this prevents the application being called from other websites. This will need to be used whenever submitting form data in a page.

Note `{{ form.as_p }}`, the Django module provides a default form that can be used. This can be customised at a later date.

Login will not work at this stage because there are no users in the database.#

### Creating a user
At this stage, rather than build a registration form we can make use of a Python command to create a user:

`python manage.py createsuperuser`

Once a user has been created, observe the entry in the database.

### navbar.html
Django inject a user into all of the html templates, this means that a signed in user can be accessed directly in each template. Observe this in navbar.html.

### settings.py
Add Django authentication settings to settings.py. These will automatically handle user requests. 

### Login next page
At this point a query string can be used to redirect a successful login to a chosen page. Here's an example:

http://localhost:8000/accounts/login?next=/about

## Commit the project to Git
At this stage the project should look somthing like this:
https://github.com/alancoleman/django-web-app-project/commit/d377a7da70d75843b42092de79fab8fe8caf53a6




