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

## Public app

Start by moving routes into the public app. 

1. Update public views.py and urls.py with public url routes
2. Update main app views.py. Note the modification of the path with the empty route URL. It uses the new include function and passes a modular path the the public app
3. Update the Django Auth Settings in settings.py to use the public app routes
4. Do the same for the accouts app
