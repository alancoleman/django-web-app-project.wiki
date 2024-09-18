## Hackershack
* How to make a website with Python and Django - BUILD A CONTACT PAGE WITH DJANGO FORMS (E07)
* https://www.youtube.com/watch?v=94ylwr2r3Hs

## Create a new app

1. Create a `contact` folder in the `apps` directory
2. Run make command to create the app. `make compose-manage-py cmd="startapp contact hackershack_website/apps/contact"`
3. Update `INSTALLED_APPS` in `settings.py` with the new application definition
4. Create a `urls.py` file in the `apps/contact` directory
5. Ensure that the the `name` variable in `class ContactConfig(AppConfig)` in `apps/contact/apps.py` is named the same as it is in `INSTALLED_APPS` in `settings.py`
6. Update `apps/contact/urls.py` with the relevant content from `apps/public/urls.py`
7. Update `apps/contact/views.py` with the relevant content from `apps/public/views.py`
8. update `urls.py` with a path to the new app

## Create the form

1. Extend the Django forms class in `apps/contact/forms.py` with the required form fields
2. Import the bleach module in `apps/contact/views.py`, also reference in requirements.
3. Add the form HTTP response POST implementation into `apps/contact/views.py`
4. Add the `django.core.mail` function to `apps/contact/views.py`
5. Add the website settings to `apps/contact/views.py`
6. Inject the form into `templates/contact.html` using a for loop that references the Django form class extension in `apps/contact/forms.py`
7. Add an `EMAIL_BACKEND` setting to settings.py. There are many different options, that used for this project prints the email to the console rather than actually sending
8. Add `DEFAULT_FROM_EMAIL` setting to settings.py
9. Note the way the form is created and how the success and errors are handle
10. To send an email a service like SendGrid is going to need to be implemented

