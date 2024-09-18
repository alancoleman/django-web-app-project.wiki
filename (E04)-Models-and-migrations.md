## Hackershack
* How to make a website with Python and Django - MODELS AND MIGRATIONS (E04)
* https://www.youtube.com/watch?v=lCREG7J7JMg&t=1s

## Additional dependencies

There are two dependencies that can be used to aid development, Black and mypy. These are added to the dev.txt file in the requirements directory.

`black==19.10b0` \
`mypy==0.782`

Black will make code a little cleaner and typesafe. mypy adds code hinting.

## Apps

The application currently uses only third party apps, however apps can be developed for use with a project in house.

### Create a new app

1. Create a new apps folder with directories for `accounts` and `public` apps
2. Create the public app using `python manage.py startapp public hackershack_website/apps/public`
3. Create the accounts app using `python manage.py startapp accounts hackershack_website/apps/accounts`
4. Observe the new files that have been added to the directory

## Public and account apps

Start by moving routes into the public app. 

1. Update public views.py and urls.py with public url routes
2. Update main app views.py. Note the modification of the path with the empty route URL. It uses the new include function and passes a modular path the the public app
3. Update the Django Auth Settings in settings.py to use the public app routes
4. Do the same for the accouts app

### Module configuration error

On starting the server an error may appear regarding the accounts module. This can be rectified by ensuring that the name of the module is the same in settings.py as it is in apps/accounts/apps.py. In this scenario it is `hackershack_website.apps.accounts`.

This issue has been successfully documented below.

https://stackoverflow.com/questions/71529767/django-core-exceptions-improperlyconfigured-cannot-import-apps-accounts-ch


## Models

Take a look at the SQLite database tables and note the auth tables that were created when a migrate command was previously run on the database. They were all created by Django models and will be used to interface with the database through the app code.

As an example a model is going to be created that adds additional functionality to the users profile. To do this a model will need to be defined in the accounts app.

Observe models.py in the accounts app. Whenever a model is added to this file and migration is run, Django will create a script which will tell the program how to create tables in the database that will support that model. 

At this stage we haven't registered this app with the Django project, so restarting the the server with the code present won't do anything. Register the app by adding the app name to INSTALLED_APPS in settings.py, something like this `"hackershack_website.apps.accounts"`.

At this stage `python manage.py makemigrations` can be run in the terminal, this will build a migrations script that will appear in the /migrations directory. The migrations output is system generated code that can be changed by the user.

If `python manage.py runserver` is run an error will be returned referencing an unapplied migration.

Apply migrations by running `python manage.py migrate`. If the operation is successful the new tables will be available in the database. Notice the naming convention of the new tables with reference to the module app that they apply to.

### Migration files

If the database were deleted then the running the migration commands would rebuild the database tables, however there would be no data. There can be more than one migration file, in fact a new one is created every time `python manage.py makemigrations` is run and something new is picked up.

## Admin interface
http://localhost:8000/admin/

This is the Django admin interface, not that created by the apps in the example above. However this interface can be used to update models created in other apps. To do that you'll need to register your app with the Django interface.

In this example the accounts model will be registered with the Admin interface by updating apps/accounts/admin.py with the models.

Models can be updated and migrated during development.

## Adding data to site

Since the Admin interface has been updated and additional data is now being collected, the next step is to display that data in the profile that was created earlier.

Update the `templates/accounts/profile.html` with html and embedded python to access the data. This example in particular is a good way of accessing content that has been described in the models.



